# Health Check

A weekly runbook for spotting production regressions. Each section is self-contained: read it, run the queries, judge the numbers against the "healthy" note. Nothing here mutates anything — all reads.

Credentials: the read-only Cloudflare API token and account ID live in the repo's gitignored `.envrc` (the "Read-only" comment block). Never commit them; never paste them into a doc or a PR.

```sh
CF_TOKEN=…   # cfat_… from .envrc
ACCT=7822da9c68cfce969e63d07534969359
```

## Worker

The `seascape-tiles` Worker serves the raster/vector tiles. Its overzoom path decodes a parent WebP, resamples, and re-encodes — the memory-heavy step that has failed under load before ([#67](https://github.com/openwatersio/seascape/pull/67)). Observability logging is on (`observability.logs.enabled`) without per-request invocation logs, so the Worker's `console.log` lines are queryable for the last 7 days. Request outcomes come from Workers analytics, not the logs.

### 1. Which version is live

An error's `scriptVersion.id` only means something once you know what's deployed. Confirm the live version (and the release prefix it serves) before trusting any log:

```sh
curl -s "https://api.cloudflare.com/client/v4/accounts/$ACCT/workers/scripts/seascape-tiles/deployments" \
  -H "Authorization: Bearer $CF_TOKEN" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); dep=d['result']['deployments'][0]; print(dep['created_on'], [v['version_id'] for v in dep['versions']])"

# Release prefix (which R2 snapshot it reads):
curl -s "https://api.cloudflare.com/client/v4/accounts/$ACCT/workers/services/seascape-tiles/environments/production/settings" \
  -H "Authorization: Bearer $CF_TOKEN" \
  | python3 -c "import sys,json; b=json.load(sys.stdin)['bindings']; print({x['name']:x.get('text') for x in b if x['type']=='plain_text'})"
```

### 2. Count runtime failures

Workers analytics counts every invocation by how it ended, including the ones the runtime kills before any `console.log` runs (an isolate out of memory or CPU). The token needs Account Analytics read. This counts the last 7 days:

```sh
FROM=$(python3 -c "import time; print(time.strftime('%Y-%m-%dT%H:%M:%SZ', time.gmtime(time.time()-7*86400)))")

curl -s https://api.cloudflare.com/client/v4/graphql \
  -H "Authorization: Bearer $CF_TOKEN" -H "Content-Type: application/json" \
  -d "{\"query\":\"{viewer{accounts(filter:{accountTag:\\\"$ACCT\\\"}){workersInvocationsAdaptive(limit:100,filter:{scriptName:\\\"seascape-tiles\\\",datetime_geq:\\\"$FROM\\\"}){sum{requests} dimensions{status}}}}}\"}" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['errors']) if d.get('errors') else [print(r['dimensions']['status'], r['sum']['requests']) for r in d['data']['viewer']['accounts'][0]['workersInvocationsAdaptive']]"
```

`clientDisconnected` and `responseStreamDisconnected` are clients that left mid-request. Any status besides those and `success` (`exceededResources`, `scriptThrewException`, …) is a request the runtime ended. To see when they happened, add `datetimeMinute` to `dimensions`, add `status_notin:[\\\"success\\\",\\\"clientDisconnected\\\",\\\"responseStreamDisconnected\\\"]` to the filter, and raise `limit`.

`success` does not mean the response was good. The Worker catches its own errors and answers 500, which counts as `success` here; those show up only as `unhandled` lines in the logs (step 3).

### 3. Query the logs

Workers observability (the same store the dashboard's "Logs" tab reads) is queried via the telemetry endpoint. The body needs a `parameters` wrapper; `filters[].key` uses the dotted event field (`$metadata.message`, …). This pulls the last 24h of decode errors:

```sh
NOW=$(python3 -c "import time; print(int(time.time()*1000))")
FROM=$(python3 -c "import time; print(int((time.time()-24*3600)*1000))")

curl -s "https://api.cloudflare.com/client/v4/accounts/$ACCT/workers/observability/telemetry/query" \
  -H "Authorization: Bearer $CF_TOKEN" -H "Content-Type: application/json" \
  -d "{\"queryId\":\"q1\",\"view\":\"events\",\"limit\":500,\"dry\":false,
       \"timeframe\":{\"from\":$FROM,\"to\":$NOW},
       \"parameters\":{\"datasets\":[\"cloudflare-workers\"],
         \"filters\":[{\"id\":\"f1\",\"key\":\"\$metadata.message\",\"type\":\"string\",
                       \"operation\":\"includes\",\"value\":\"Decoding error\"}]}}" \
  > /tmp/events.json
```

The catch-all handler logs `unhandled <path>: <error>` for each 500 it returns: run the query again with `"value":"unhandled "` to count them. For a broad sweep, drop `filters` entirely to see every line the Worker logged; a request that logged nothing has no event. `operation` is one of `includes` / `eq` / `neq` / `exists`. `limit` caps at a few hundred per call, and a result that reaches it is truncated, so its count is a floor. When that happens, split `timeframe` into shorter windows or narrow the filter, and add up the runs.

### 4. Aggregate

Raw events lie about scale — one bad tile requested a thousand times looks like a thousand problems. Collapse to distinct causes. For the decode errors, the useful key is the *parent* tile actually being decoded (the message reports the overzoom target, not the parent):

```python
import json, re, collections
evs = json.load(open('/tmp/events.json'))['result']['events']['events']
parents = collections.Counter()
for e in evs:
    m = re.search(r'overlay (\S+) overzoom z(\d+) failed at (\d+)/(\d+)/(\d+)', e['source']['message'])
    if m:
        f, sz, z, x, y = m[1], int(m[2]), int(m[3]), int(m[4]), int(m[5])
        lv = z - sz
        parents[(f, sz, x >> lv, y >> lv)] += 1             # the tile that failed to decode
print('distinct failing parent tiles:', len(parents))
for k, v in parents.most_common(15): print(f'  {k[0]} z{k[1]}/{k[2]}/{k[3]}  ×{v}')
```

Also bucket `e['timestamp']` by minute — a tight burst points at load/memory pressure; an even spread points at a persistently broken tile or a code bug.

### 5. Is a suspect tile actually corrupt?

A "Decoding error" is almost never bad bytes in R2 — confirm before chasing the pipeline. Fetch the failing parent straight from the Worker and decode it locally; if `dwebp` (libwebp CLI) is happy, the data is fine and the fault is runtime memory pressure, not the tile:

```sh
curl -s "https://tiles.openwaters.io/seascape/9/282/149.webp" -o /tmp/t.webp
dwebp /tmp/t.webp -o /dev/null   # "Decoded … 512 x 512" = valid; the R2 tile is not the problem
```

### Healthy

Near-zero runtime failures (step 2) and `unhandled` lines (step 3) over a week. The overzoom path is the usual offender; a burst of `Decoding error` lines with `exceededResources` or `scriptThrewException` requests clustered in the same minutes is the [#67](https://github.com/openwatersio/seascape/pull/67) failure mode (isolate OOM under concurrent overzoom) — if it recurs, the `limiter(4)` cap in `worker/src/index.ts` is the knob to raise. A steady trickle on one fixed tile instead means that tile genuinely won't decode; fetch it (step 5) and, if `dwebp` also fails, rebuild it in the pipeline.

## GitHub Actions

Six workflows keep production fed. Two run on a schedule and are the ones that rot silently — a red scheduled run sends an email but nobody's watching Actions day to day, so check them here. Cadence: **Sources** weekly Mon 06:23 UTC (refresh/mirror data sources to R2), **GC** weekly Tue 04:17 UTC (prune old R2 releases). CI runs on every push; Build and Release are manual (`workflow_dispatch`); Deploy preview worker runs on push. `gh` reads the `openwatersio/seascape` repo — run these from a checkout, or add `-R openwatersio/seascape`.

### 1. Any scheduled run red lately?

```sh
gh run list --workflow Sources -L 5
gh run list --workflow GC -L 5
```

`completed / success` on the most recent of each is healthy. `failure` is the thing to open.

### 2. Why did the weekly Sources run fail

Sources fans out one matrix job per `sources/<id>/` with `fail-fast: false`, so one bad source shows as a red run while the rest refresh fine — and the build keeps covering the failed source from its last-good `bounds.csv`, so a single red Sources run is **not** a production outage, just a stale-by-one-week source. Find which source, then read only its failing step:

```sh
RUN=$(gh run list --workflow Sources -L 1 --json databaseId -q '.[0].databaseId')
gh run view "$RUN"                       # which matrix job(s) are ✗
gh run view "$RUN" --log-failed | tail -40   # the actual traceback
```

The common failure is an upstream data server (EA/Defra, NOAA, EMODnet) being flaky mid-fetch — a wall of `download … failed (404 …); retry` lines that the retry loop mostly rides out, plus one source that tips over. Re-running usually clears a transient one:

```sh
gh run rerun "$RUN" --failed
```

If the same source fails two weeks running, it's not transient — the upstream API, URL scheme, or (for `uk_surfzone`) the public subscription key has changed; regenerate its `file_list.txt` with the source's `harvest.py`.

### Healthy

Latest **Sources** and **GC** runs both `success`. A one-off red Sources run from a flaky upstream is expected noise — re-run its failed jobs. A source red for two consecutive weeks means the upstream drifted and its harvester needs attention; the build is unaffected until then.

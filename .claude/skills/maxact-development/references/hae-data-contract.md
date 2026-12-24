# Health Auto Export data contract

**Most of this is now verified against a real device** (Phase 1, HAE 1.1.0, 2026-09-18) rather than
inferred from documentation. Where measured behaviour contradicts the vendor's docs or their
reference server, the measurement wins and is marked *measured*.

Secondary sources: the vendor help centre (`help.healthyapps.dev`), the MCP server repo
(`HealthyApps/health-auto-export-mcp-server`), and their REST receiver
`HealthyApps/health-auto-export-server` (`server/src/models/Workout.ts`).

**The reference server has no license file.** Read it as documentation. Do not copy code from it.

## Units — read them, never assume *(measured, with a controlled experiment)*

Every scalar is a `{qty, units}` pair. **The unit strings are user preferences and change under
you**, so the canonical model must normalise to SI at decode time and must never persist the
incoming unit string as truth.

Observed directly: **two** preferences were changed together — energy set to kcal, and
**"Localize Units" turned on** — between two otherwise identical `get_workouts` calls twelve
minutes apart, against the same workout.

| Field | before | after |
|---|---|---|
| `activeEnergyBurned`, `totalEnergy`, `activeEnergy`, `basalEnergy` | `kJ` | `kcal` |
| `heartRate.*`, `avgHeartRate`, `maxHeartRate`, `heartRateData[]` | `count/min` | `bpm` |
| `stepCount[]` | `count` | `steps` |
| `stepCadence[]` | `count/min` | `count/min` (unchanged) |
| `distance`, `cyclingDistance` | `km` | `km` |
| `speed`, `avgSpeed`, `maxSpeed` | `km/hr` | `km/hr` |
| `elevationUp`, `elevationDown` | `m` | `m` |

Because two settings moved at once, this does **not** isolate which one caused which change. What
it does establish:

1. **There is a "Localize Units" toggle that rewrites unit spellings wholesale**, beyond the
   per-quantity unit pickers. The `count/min`→`bpm` and `count`→`steps` changes are most likely
   its doing — those look like HealthKit-canonical strings being swapped for display-friendly ones
   — while `kJ`→`kcal` could come from either setting. Untested either way.
2. **The remapping is not uniform.** `stepCadence` stayed `count/min` while heart rate became
   `bpm`, in the same payload. So even under localization you cannot assume that identically-shaped
   quantities share a spelling.
3. **One quantity has several spellings meaning exactly the same thing.** The decoder needs a
   synonym table per dimension, not merely a units-aware parse:

   | Dimension | Supported |
   |---|---|
   | energy | `kJ`, `kcal` |
   | length | `km`, `m` |
   | speed | `km/hr` |
   | rate | `count/min`, `bpm` |
   | count | `count`, `steps` |

   **Metric only — imperial is deliberately out of scope** (decided 2026-09-18; the user doesn't
   need it). `mi`, `ft`, `mi/hr` and friends must therefore hit the same hard failure as any other
   unknown unit. That is the point: if HAE's locale ever flips, sync stops with a clear error
   instead of quietly reporting miles as kilometres.

An unrecognised unit must be a loud decode failure, never a silent pass-through: a workout showing
1122 "calories" because `kJ` was read as `kcal` is a plausible-looking wrong number, which is the
worst kind.

**Conversion is lossless, so no HAE setting is preferable to another** *(measured)*. The same
workout exported under both settings gave `1121.8603941990377 kJ` and `268.13106935923463 kcal`;
dividing by 4.184 reproduces the second exactly, delta 0. Unaffected fields are bit-identical,
including full-precision values like `avgHeartRate = 140.04751754400314`. HAE emits raw doubles and
converts exactly rather than rounding to a display value. There is therefore nothing to gain by
asking the user to configure HAE a particular way — normalise whatever arrives.

Both vocabularies are covered by fixtures —
`MaxActCore/Tests/Fixtures/mcp-workouts-seconds.json` (kcal/bpm/steps) and
`mcp-workouts-kJ-countmin.json` (kJ/count-min/count).

> **Corrected 2026-09-18.** An earlier version of this file claimed heart rate used `count/min` in
> some fields and `bpm` in others *within one payload*. That was wrong: it compared two captures
> taken either side of the preference change. Within a single capture the spelling is consistent.

## Envelope

Every JSON export, over every transport, is wrapped the same way:

```json
{ "data": { "metrics": [ ... ], "workouts": [ ... ] } }
```

Both keys are optional. A push that contains only metrics is normal and must not be treated as an
error.

## Workout object (format v2)

**Required — these five are the only fields guaranteed present:**
`id`, `name`, `start`, `end`, `duration`.

**Optional:** `distance`, `activeEnergyBurned`, `activeEnergy`, `totalEnergy`, `intensity`,
`heartRateData`, `heartRateRecovery`, `stepCount`, `stepCadence`, `flightsClimbed`, `speed`,
`avgSpeed`, `maxSpeed`, `elevationUp`, `elevationDown`, `temperature`, `humidity`, `location`,
`isIndoor`, `route`, `metadata`, plus swimming (`lapLength`, `strokeStyle`, `swolfScore`,
`salinity`, `totalSwimmingStrokeCount`, `swimCadence`) and cycling (`cyclingCadence`,
`cyclingDistance`, `cyclingPower`, `cyclingSpeed`) fields.

**Undocumented but present *(measured)*:** `heartRate`, `avgHeartRate`, `maxHeartRate`,
`basalEnergy`, `source`, `walkingAndRunningDistance`, `cyclingDistance`. Expect more to appear —
decode leniently.

Shapes that differ from what the docs and reference server suggest *(all measured)*:

- **`source` is an object at workout level**: `{"name": "WorkOutDoors", "identifier": "net.workoutdoors.workoutdoors"}`.
  Inside series samples it is a plain string (`"MaxWatch7"`). Decode both.
- **`location` is a string, not a coordinate**: `"Outdoor"` / `"Indoor"` — it's the HealthKit
  session location type. The workout's position comes only from `route`.
- **`heartRate` is a summary object**, `{"min": {...}, "avg": {...}, "max": {...}}`, each a
  `{qty, units}` pair — and `avgHeartRate` / `maxHeartRate` duplicate two of them at top level.
- **`heartRateData` samples carry no `source` key**, though the reference server's schema marks it
  required.
- `metadata` came back as `{}` even with `includeMetadata: true`.

Treat **everything except the five required fields as optional**, regardless of what the docs
suggest. The vendor's own Mongo schema marks `activeEnergyBurned` required while their TypeScript
interface marks it optional — the docs are not a reliable guide to presence.

Optional fields are **absent**, not null, when unavailable. Unknown keys must decode without
throwing, so an HAE update can't brick sync.

## Measurements

Scalar quantities are objects, not numbers:

```json
{ "qty": 12.5, "units": "km", "date": "...", "source": "Apple Watch" }
```

Never assume the unit — read `units` and convert. The app's canonical model stores SI (metres,
seconds, kilocalories).

## Dates

Format is `yyyy-MM-dd HH:mm:ss Z`, e.g. `2024-02-06 07:00:00 -0800`. The offset is always present.
Parse with a `DateFormatter` pinned to `en_US_POSIX` and this format — never with a fixed time zone,
or workouts recorded while travelling land on the wrong day. `MaxActCore.haeDateFormat` holds the
string; `HAEDateFormatTests` guards the behaviour.

## Route points

Ten keys, all present in practice *(measured)*: `latitude`, `longitude`, `timestamp`, `altitude`,
`speed`, `course`, `horizontalAccuracy`, `verticalAccuracy`, `speedAccuracy`, `courseAccuracy`.
The last three are undocumented.

**Sampled at 1 Hz** — a 3.5-hour hike produced 12,645 points. Full fidelity; no downsampling needed
on the phone side, and plenty of reason to downsample before drawing.

Intervals are *not* uniform: median 1 s but individual gaps of 1800–3000 s appear where the workout
was paused. Never assume evenly spaced samples, and don't interpolate across a long gap — it would
draw a straight line through a pause. Point timestamps span the full wall clock: `sum(dt)` equalled
`last - first` exactly in all five measured workouts, so pauses are visible as gaps rather than
being elided.

### Bad fixes have a specific signature *(measured over five workouts)*

A point with **no `speed` and `horizontalAccuracy` above ~30 m is not a real position.** Every
kilometre-scale teleport found — worst case 1,826 m between samples 1 s apart — matched that
combination. Accuracy separates the populations cleanly: fixes carrying a speed had a median
accuracy of 8–16 m, fixes missing one 35–39 m. Filtering on it drops 0.0–0.7% of a route.

Either condition alone is *not* grounds for suspicion. Plenty of good fixes carry no speed, and a
poor-accuracy fix still carries usable position.

Do **not** try to detect artifacts by implausible instantaneous speed. At 1 Hz the noise floor is
several m/s: a walking ceiling of 3 m/s flags 3–5 metre steps, and a ceiling high enough to avoid
that never fires. See `RouteQuality` for the full write-up.

**Accuracy is a proxy; "no speed" is the real signal** *(re-measured 2026-10-10 over 8 routes,
16,699 points)*. There were exactly 10 out-and-back jumps over 100 m. **All 10 were speedless and no
fix carrying a speed ever made one** — but one had an accuracy of 27 m, inside the limit, and its
phantom 2.5 km wrecked a ride's splits (issue 11). So `RouteQuality` also drops a speedless fix that
is over 100 m from both neighbours while they sit within half that of each other: the shape of a
jump that comes straight back, which neither jitter nor real movement makes. Across the library
that adds two fixes and nothing else. What survives both rules is sub-100 m wobble on fixes *with*
a speed, worth about 1% of distance, left alone deliberately.

**A spike distorts every split, not just its own.** Splits are scaled to the workout's stated
distance, so phantom route length shrinks every real kilometre's share: one 2.5 km spike on an
8.7 km ride turned km 4–5 into "0 s / 3,600 km/h" *and* made km 1–3 and 6–9 read 13–17 km/h instead
of 19–29. If splits look uniformly slow, check `measured / workout.distanceMeters` — normal is
1.05–1.13; that ride was 1.62.

### Don't compute distance from the route

Summing raw 1 Hz steps inflated a 3.73 km walk to **5.55 km** and an 11.66 km ride to **17.39 km**
— roughly +49% in both cases, because every metre of jitter accumulates. HAE's workout-level
`distance` comes from HealthKit's fused sensors and is the figure to trust.

### `avgSpeed` is a mean of samples, not distance over time

`avgSpeed` equals the **arithmetic mean of the per-point instantaneous speeds**, matched to six
significant figures on all five workouts. It therefore includes every sample recorded while
stopped (6–27% of points) and reads 13–31% low, by an amount that varies with how much the athlete
stopped. Prefer `distance ÷ duration`.

### `duration` is moving time, not elapsed time

Measured: 509–2,154 s of `duration` against wall-clock spans of 551–6,240 s, and `duration` agreed
with a moving time derived from the route's own speeds to within 3% every time. HealthKit excludes
auto-paused segments. **But only where the watch auto-pauses** — a measured walk had `duration`
exactly equal to its 55.3-minute span while containing 12.3 minutes of standing still. So
`distance ÷ duration` is a true moving average for cycling and an elapsed average for walking.

## Heart rate

```json
{ "Min": 120, "Avg": 150, "Max": 175, "date": "...", "units": "bpm" }
```

Capitalised `Min`/`Avg`/`Max`. Bucketed aggregates whose bucket size is **controlled by
`metadataAggregation`** *(measured)*:

| `metadataAggregation` | Median HR interval | Samples, 35-min ride |
|---|---|---|
| `"minutes"` (default) | 60 s | 74 |
| `"seconds"` | **5 s** | 728 |

5 s is the Apple Watch's native workout sampling rate, so `"seconds"` is effectively lossless — the
earlier worry that TCX exports would carry coarse heart rate is resolved, provided we ask for it.
The knob is global: it re-buckets every series (`basalEnergy`, `stepCount`, `cyclingDistance`…), not
just heart rate, which is what makes it expensive.

`heartRateRecovery` is a separate series with the same shape, ~24 samples at 5 s, recorded after the
workout ends.

**At `"seconds"`, Min/Avg/Max are always identical** *(measured: 2,580 samples over five
workouts, zero exceptions)*. A 5-second bucket holds exactly one Apple Watch reading, so there is
nothing to aggregate. Don't build a min–max band on the assumption that the range means something
— at this aggregation it is always zero-width. It would only carry information at `"minutes"`.

### Apple Workout-app recordings: the export averages series samples *(measured 2026-10-14; fixed by HAE, measured 2026-12-23)*

**Fixed in HAE's 2026-12 update:** `get_workouts` now gives these at 5 s too (523, 556, 353 readings
for the three reported runs). The fallback below is kept for older HAE versions; it only fires
when heart rate is under one reading a minute.

The above holds for WorkOutDoors, which stores each reading as its own sample. The **Apple Workout
app** stores heart rate as HealthKit *series samples* — ~10-minute chunks holding a reading every
few seconds — and `get_workouts` returns **one averaged entry per chunk**, at either aggregation:
3 entries for a 30-minute run (non-integer `Avg`, Min = Max = Avg; segment metrics say
`sampleCount: 1`), while that reply's steps and energy were per second and Strava had 1 s heart
rate. The workout's summary min/max (83/169) are right — HealthKit's statistics see inside chunks.

**`get_health_metrics` has every reading:**

```json
{"start": "…", "end": "…", "metrics": "heart_rate", "aggregate": true, "interval": "seconds"}
→ {"data": {"metrics": [{"name": "heart_rate", "units": "count/min",
    "data": [{"date": "…", "Min": 90, "Avg": 90, "Max": 90, "source": "MaxWatch7"}, …]}]}}
```

367 readings at 5 s (80–169) for the same window; ~1 s per query. `aggregate: false` returned only
17 entries, and `interval: "minutes"` per-minute buckets. The detail fetch uses it whenever the
export's heart rate is under one reading a minute (`WorkoutSeries.heartRateIsSparse`), keeping the
workout's own device's readings (`source` names it, as the workout's `source.name` does).

Workout-app workouts also carry `activities`, `segments`, `splits` and `events` (pause/resume) —
the "no laps" note below was measured on WorkOutDoors workouts only.

**Probing the phone from a shell:** use `curl` (token via `-H @file`, never echoed). Homebrew's
Python is blocked by macOS Local Network privacy and fails with "No route to host" even while
`ping` and `curl` reach the phone; `swift test` (`LiveMCPTests`) works.

**Live tests and the token.** Since 48 the token is in the Keychain (service
`com.swiatlowski.MaxAct.hae`, account `token`), not the preferences. Pass it to a gated test
without printing it:
`MAXACT_LIVE_TOKEN="$(security find-generic-password -s com.swiatlowski.MaxAct.hae -a token -w)"`.
macOS may ask whether Terminal may read MaxAct's item.

### The UTC offset is the phone's zone *(measured 2026-10-28)*

`start`/`end` carry an offset, but it is the **phone's current time zone applied to that date**, not
where the workout was recorded. A 07:02 run in Switzerland came back `2025-10-20 22:01:58 -0700`, an
Illinois walk `-0800`, a Vancouver ride `-0800` in December. The instant is right; the local time
isn't. `metadata` is empty, and no field names a zone (the `.hae` format's `sourceTimeZone` has no MCP
equivalent). For local time, use the place's zone (`placeTimeZone`, from MapKit).
`LiveTimeZoneTests` re-checks it.

### HTTPS *(measured 2026-10-27, issue 48)*

Turning on HTTPS in HAE's server settings offers to **export a CA certificate**. Facts:
- The CA is self-signed: `CN=Health Auto Export MCP TLS CA`, `CA:TRUE`, valid ten years. The server
  certificate it issues names the phone's **IP** in its SAN (`IP:192.168.77.243`). It is also valid
  ten years, uses TLS 1.3, and is on the same port, 9000.
- **HAE re-issues the server certificate for the current address; the CA stays the same.** Measured
  2026-10-28: at home the leaf was new (`IP:10.0.0.158`, issued at server start), signed by the
  same CA (SHA-256 `AB:6A:…:23:96`). MaxAct synced with the CA loaded on the work network. So
  changing networks or restarting the server needs no new CA.
- **An HAE update can replace the CA** *(measured 2026-12-23)*. After the 2026-12 update the leaf
  no longer verified against the old CA (same subject name, new key); the re-exported CA
  (`94:D7:26:…:BE:CD`) did. Re-export and reload it after any HAE update. The new server
  certificate is valid **one year**, not ten, and has no extensions but the IP SAN.
- **macOS's `/usr/bin/curl` rejects the new certificate** ("format error in certificate's
  notBefore field"), even with `--cacert`. To probe from a shell: `openssl verify -CAfile <ca>`
  the leaf from `openssl s_client`, then `curl -k --pinnedpubkey sha256//<leaf key hash>`.
  MaxAct's pinning (`GuardedSession`) accepts it.
- **The 2026-12 HAE cuts HTTPS replies short** *(measured 2026-12-23)*: a full `Content-Length`,
  then the connection closes early — repeatably for some replies (a week's listing, 141,252 →
  130,978 bytes every time), occasionally for others. `URLSession` reports `-1005` "network
  connection lost". The same requests over HTTP are whole. Issue 50.
- **Apple's SSL policy rejects the server certificate even with the CA as sole anchor:** "exceeds
  maximum temporal validity period" (825 days). `GuardedSession` therefore evaluates with
  `SecPolicyCreateBasicX509` (chain to the pinned CA, dates, signatures) and no name check.
- **HTTPS and HTTP can't be mixed.** An HTTPS client against HAE on HTTP hangs: each waits for the
  other. The other way round fails at once (0.28 s, `networkConnectionLost`). `HAEWorkoutSource.connect` has a 10 s
  deadline for this.
- TLS adds nothing measurable: the phone's ~2.4 s per workout dominates.
- `LiveTLSTests` (`MAXACT_LIVE_HOST=https://…`, `MAXACT_LIVE_CA=<pem>`) times a week's sync, and
  checks that the phone is refused without the pin.

### Interval-style Workout-app routes arrive partial *(measured 2026-10-14; fixed by HAE, measured 2026-12-23)*

**Fixed in HAE's 2026-12 update:** the three reported runs now return their whole routes (100% of
the workout, within metres of Strava's track). The Strava fill below stays for older HAE versions;
it only fires on a route covering under half its workout.

For Workout-app recordings with several `activities` (intervals), `get_workouts` with
`includeRoutes` returned **one piece of the route** — 57 s of a 30-minute run, 26 s of 48 minutes,
15 of 90 minutes — consistent with HealthKit holding several route samples and the export taking
one. Narrowing the window doesn't help (it selects workouts). MaxAct fills these from Strava
(`WorkoutSeries.routeIsIncomplete`, `StravaClient.route(ofActivity:)`); 415 other routes covered
≥ 98% of their workouts.
Checked 2026-10-14 on a 28-interval run: the piece is exactly one interval (the third); every
`get_workouts` variant (aggregation, metadata on/off, a whole-day window) and **HAE's manual JSON
and GPX export** return the same 28 points. A window inside the workout returns nothing (windows
select workouts by start). There is no HAE path to the rest; reported to the developer.

## No laps or splits on the MCP path

The workout object has **no lap, split, segment or interval data at all** — only swimming carries
`lapLength`/`strokeStyle`. Anything split-shaped has to be derived from the route, which brings its
own measured pitfalls: scale cumulative distance to the workout's stated total, use *moving* time
per split, and smooth altitude before totalling gain. See `WorkoutSplits` for the numbers.

`.hae` files *do* carry `intervals` with `laps`, `segments`, `splits` and `events` — HealthKit's
own figures rather than our reconstruction, plus explicit `pause`/`motionResumed` events. That is
the strongest remaining argument for building the `.hae` reader.

## Sync paths

All three require an HAE **Premium** subscription. Apple forbids health data access while the phone
is locked, so *every* path only moves data while the phone is unlocked. That is not a bug to work
around.

**No path is hands-off.** Sync to Mac is often described as "automatic", but it too needs Health
Auto Export open on the phone — it is automatic in the sense that the Mac doesn't drive it, not in
the sense that it runs unattended. Treat "the user must have HAE open on an unlocked phone" as a
fixed constraint of this whole design, and build sync UI that says so plainly rather than implying
background magic.

### MCP server over HTTP(S) (Mac pulls) — the chosen path *(all measured)*

**The help pages describe the TCP transport's simplified `callTool` shape. The HTTP transport is
real MCP Streamable HTTP and that shape does not work on it.** A bare `callTool` gets
`-32600 Missing or invalid Mcp-Session-Id`. The actual sequence:

1. `POST http://{LAN_IP}:9000/mcp`, `method: "initialize"`, params
   `{protocolVersion: "2025-06-18", capabilities: {}, clientInfo: {...}}`.
   Headers: `Content-Type: application/json`, `Accept: application/json, text/event-stream`,
   `Authorization: Bearer <token>`.
2. Read **`Mcp-Session-Id`** from the *response headers* and send it on every later request.
3. `POST` the `notifications/initialized` notification.
4. `tools/list` and `tools/call` — the standard MCP method names, not `listTools`/`callTool`.

`tools/list` **works**, contrary to the docs; the "non-functional" note applies to the TCP
transport. Use it to resolve the contract instead of guessing tool names. Server identifies itself
as `Health Auto Export` version `1.1.0`, whose tools are `get_workouts`, `get_health_metrics`,
`get_symptoms`, `get_medications`, `get_ecg`, and so on.

`get_workouts` schema, with defaults straight from `tools/list`:

| Argument | Type | Default | Notes |
|---|---|---|---|
| `start`, `end` | string | — | required; `yyyy-MM-dd HH:mm:ss Z` |
| `includeRoutes` | bool | **`false`** | must be asked for explicitly |
| `includeMetadata` | bool | `true` | all the time-series, plus `avgHeartRate`/`maxHeartRate`/`isIndoor`/`location` |
| `metadataAggregation` | string | `"minutes"` | `"seconds"` for native-fidelity heart rate |

Tool results arrive MCP-wrapped: `result.content[0].text` is a **JSON string** that must be parsed
again to reach the `{"data": {"workouts": [...]}}` envelope.

**Cost is query time on the phone, not bytes.** Roughly **2.3–2.5 seconds per workout**, essentially
independent of whether routes or metadata are requested:

| Request | Workouts | Payload | Time |
|---|---|---|---|
| summary only (`includeMetadata: false`) | 101 | 0.12 MiB | 234 s |
| metadata, minutes, no routes | 16 | 0.73 MiB | 41 s |
| metadata, minutes, **with routes** | 16 | 16.4 MiB | 49 s |
| metadata, **seconds**, with routes — one 3.5 h hike | 1 | 14.0 MiB | 18 s |

So: ~46 KB per workout of minute-resolution metadata, ~1 MB per workout of route, ~1.5 MB per
workout of second-resolution metadata. A single long workout tops out around 14 MiB, comfortably
within one response — no chunking needed *within* a workout.

Do **not** use `includeMetadata: false` to make list sync cheap. It saves little time (time scales
with workout count regardless) and it drops `avgHeartRate`, `maxHeartRate`, `isIndoor` and
`location`, all of which the list view wants.

**Therefore, fetch in two tiers** — this also answers the old question of when detail is fetched:

- **List sync:** `includeRoutes: false`, `metadataAggregation: "minutes"` over a date window.
- **Detail / export:** re-request that one workout with a narrow `start`/`end` window,
  `includeRoutes: true`, `metadataAggregation: "seconds"`.

**The server stops when HAE is backgrounded**, and at ~2.4 s/workout a multi-year backfill is tens
of minutes of foreground time. Sync must be explicit, chunked by month, resumable, and show
progress.

### REST API (phone pushes)

- The phone POSTs the envelope above to a URL you configure, with arbitrary custom headers for auth.
- The reference server listens on `POST /api/data` and sets a **200 MB** body limit — bodies are
  genuinely large. A naive hand-rolled HTTP parser is not sufficient, and the Network framework has
  **no HTTP server protocol**, so this path means either real HTTP parsing or an SPM dependency.
- iOS background tasks get roughly 30 seconds, which makes multi-year backfill impractical here.
- The reference server upserts workouts and routes into separate collections, both keyed on workout
  `id` — the same split (summary row + series blob) MaxAct uses.

### Sync to Mac (iCloud `.hae` files)

- **The real path is the app's own ubiquity container, not iCloud Drive proper** *(measured)*:
  `~/Library/Mobile Documents/iCloud~com~ifunography~HealthExport/Documents/`. The docs' "iCloud
  Drive → Auto Export" is how Finder and the Files app *present* that container — there is no
  `Auto Export` folder under `com~apple~CloudDocs`. (`ifunography` is HAE's developer.)
- Consequence for a sandboxed app: this is **another app's** container, so we cannot read it from
  our own ubiquity entitlement. It requires the user to pick the folder in an open panel and a
  retained security-scoped bookmark. Finder does show it under iCloud Drive as "Auto Export", so
  the user can navigate to it, but it's a real extra step this path carries.
- Expected layout below that: `AutoSync/{Health Metrics,Workouts,Routes}`.
- Layout *(measured)*: `AutoSync/Workouts/<code>_<yyyyMMdd>_<UUID>.hae`,
  `AutoSync/Routes/<workout-UUID>.hae`, `AutoSync/HealthMetrics/<metric_name>/<yyyyMMdd>.hae` —
  metrics are one file per metric per day.
- The folder needs Finder's *Keep Downloaded* or the files are dataless cloud placeholders.

#### The `.hae` container — reverse engineered *(measured)*

Two layouts, both LZFSE, which macOS decodes natively via
`(data as NSData).decompressed(using: .lzfse)`:

```
HealthMetrics dailies:   "HAE1" magic, then repeating [uint32 big-endian length][LZFSE block]
Workouts and Routes:     a bare LZFSE stream (starts "bvx2"), possibly several concatenated
```

An LZFSE stream ends with the 4-byte marker `bvx$`, which is how to split concatenated streams.
Each decodes to UTF-8 JSON. Typical ratios: a route went 201 KB → 626 KB, a workout 3.6 KB → 21 KB.

**This is not the REST/MCP schema.** It is a different, richer one, and self-describing:
`schema: {"name": "workout-cache", "version": 2, "minimumReaderVersion": 2}` (routes say
`workout-route-cache`). Check `minimumReaderVersion` before parsing and refuse politely if it
exceeds what we support.

Workout file highlights:

| Field | Note |
|---|---|
| `measurements` | The one to use. `{value, unit, origin}` per quantity in **SI** (`kJ`, `m`, `m/s`, `s`), with provenance: `workout`, `metadata`, `routeDerived`, `sampleOverlapEstimate`. |
| top-level `activeEnergy`, `avgSpeed`, … | Display-unit duplicates of the above (`268.13` kcal vs `measurements.activeEnergy` = `1121.86` kJ). Ignore them. |
| `activity` | `{code: "cycling", platformType: 13}` — **the HKWorkoutActivityType raw value**, unlike MCP's display name. |
| `intervals` | `activities`, `laps`, `segments`, `splits`, `events`. Splits carry per-km `distance`/`heartRateMinimum`/`activeEnergy` with `qty`/`units`/`origin`/`sampleCount`. Events are `pause`/`motionPaused`/`motionResumed` with `typeCode` — these explain the multi-minute gaps in route timestamps. |
| `sourceTimeZone` | IANA identifier (`America/Creston`). MCP only ever gives a UTC offset. |
| `heartRateStatistics` | `{average, minimum, maximum, unit}` only — **no heart-rate time series.** |
| `producer`, `source` | App version/build/platform, and the recording app. |

Route file: `{id, workoutID, activityCode, name, schema, units, locations[]}` where `units` declares
`{speed: "m/s", course: "deg", altitude: "m", accuracy: "m"}` once for the file. Location keys are
`latitude`, `longitude`, `elevation`, `hAcc`, `vAcc`, `speed`, `time` — note the **different names
from MCP** (`elevation` not `altitude`, `hAcc` not `horizontalAccuracy`) and **no `course`,
`courseAccuracy` or `speedAccuracy`**, despite `units` mentioning course. Point count matched MCP
exactly for the same workout (2922), so there is no loss of route fidelity.

**All timestamps are Apple-epoch doubles** (seconds since 2001-01-01 UTC), not the
`yyyy-MM-dd HH:mm:ss Z` strings the other transports use. Use `Date(timeIntervalSinceReferenceDate:)`.

**Heart rate: available, by joining** *(measured)*. The workout file has no series, but slicing
`HealthMetrics/heart_rate/<date>.hae` by the workout's `start`/`end` gives **728 samples at 5 s
median — byte-for-byte the same count MCP returns** with `metadataAggregation: "seconds"`. Two
wrinkles: the daily files are keyed by *local* day, so a workout crossing local midnight needs two;
and a workout's wall-clock span can far exceed its `duration` (94.7 min vs 35 min in the sample,
because of pauses), so slice on `start`/`end`, never on `start + duration`.

**Delivery is complete per day, but which days arrive is unpredictable** *(measured)*. Files are
one workout each — no per-day aggregation. Where a day had synced, it was exactly right: 3 workout
files for 2026-09-18 against MCP's 3, identical route point counts and heart-rate sample counts.
The problem is coverage: after a manual one-week sync, `Workouts/` held only two days (09-18, 09-19)
while `heart_rate/` and `step_count/` held all eight (09-13…09-20). Workouts arrived in a single
burst and then stopped. This matches HAE's own warning that incremental backfill of existing data
"will take a long time if left solely to automatic syncing" — and there is no way for us to force
it, which is the substantive argument against relying on `.hae` alone.

- Sandbox cost: this is **another app's** ubiquity container, so it needs a user-selected folder
  and a retained security-scoped bookmark; we cannot reach it with our own iCloud entitlement.

### Manual export (the backfill path)

Not an automation, and the only path with no 30-second window and no foreground requirement. JSON
(one file, all types) plus optional per-workout GPX route files, any date range, shared out via the
Files app. This is how years of history get imported in one pass, whichever live path wins.

## Response times *(measured 2026-10-14, real phone, HAE 1.1.0, foreground)*

| Request | Time |
|---|---|
| `initialize` + `tools/list` | 0.05–0.6 s |
| `get_workouts`, 1 day, no routes | ~3 s |
| `get_workouts`, 7 days, no routes | 11–16 s |
| `get_workouts`, 14 days, no routes | 19–21 s |
| `get_workouts`, **empty** week *(2026-10-25)* | 0.17–0.18 s (the first call of a session 1.0 s) |
| `get_workouts`, **empty** month, year or decade *(2026-10-25)* | 0.02–0.05 s |
| `get_workouts`, 7 days with 11 workouts *(2026-10-25)* | 23–26 s, ~2.1 s per workout |

**Listing time comes from the workouts in the window, not its length.** An empty decade answers in
0.03 s, so empty windows are nearly free and a weekly walk through years of nothing costs a minute
or two (issue 24). Interactive features must still budget for populated windows: a check that put one
short timeout over the whole exchange reported a healthy phone as unreachable. Time the handshake
separately from the listing.

**The phone's address changes with the network** *(user, 2026-10-25)*: 10.0.0.x at home,
192.168.x.x at work. Never assume the last one. Ask, or read it from HAE's Server screen, before any
live call. MaxAct's stored `syncHost` may be stale too. A timeout or "no route" to the old address
usually means a different network, not a broken server.

**Python scripts: macOS Local Network privacy applies per binary.** After a Homebrew update its
`python3` got `[Errno 65] No route to host` to the phone while `curl` and `ping` worked. The system
`/usr/bin/python3` (3.9) still had access, so the `Spikes/` scripts keep `from __future__ import
annotations` to run under it.

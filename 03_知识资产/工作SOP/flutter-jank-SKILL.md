---
name: flutter-jank
description: >-
  Diagnose Flutter jank from a DevTools performance snapshot or a Perfetto trace
  of a Flutter app: which frames missed 16.67ms, whether the UI thread or the
  Raster thread is at fault, and how much pipeline back-pressure occurred. Use
  when the user has a dart_devtools_*.json export, a .pftrace from an Android
  Flutter app, or asks why a Flutter UI stutters.
---

# Flutter jank triage

Flutter draws with two threads. A frame is on time only when both fit in the
vsync budget (16.67ms at 60Hz, 8.33ms at 120Hz):

- **UI thread** (`1.ui`): build, layout, paint. Slow here = Dart/Widget work.
- **Raster thread** (`1.raster`): turns layer trees into GPU work. Slow here =
  shaders, Impeller/Skia, texture upload, overdraw.

Jank is whichever of the two overruns. Do not report a cause before the two are
separated.

## Getting a trace

- **DevTools export** (`dart_devtools_*.json`, Chrome traceEvents format): feed
  it straight to `trace_processor`. This is the preferred source.
- **Android Perfetto capture** (`.pftrace` / `.perfetto-trace`) of a Flutter app:
  works the same; the tracks are named `1.ui`, `1.raster`, `1.platform`.
- Recording from a device: use the bundled `perfetto` skill's Android recording
  workflow. The app must be a **profile** build — debug-mode timings are useless.

## Setup

```sh
export PATH="/Users/panruiqi/.agents/bin:$PATH"   # bundled trace_processor
trace_processor --version
```

Run a query as: `trace_processor query <trace> "<SQL>"`, or put the SQL below in
a file and use `trace_processor query -f queries.sql <trace>`.

## The four queries

### 1. UI thread cost per frame

```sql
WITH b AS (
  SELECT s.ts ts, lead(s.ts) OVER (ORDER BY s.ts) next_ts
  FROM slice s
  JOIN thread_track tt ON s.track_id = tt.id
  JOIN thread th ON th.utid = tt.utid
  WHERE s.name = 'Animator::BeginFrame' AND th.name LIKE '%ui%'
)
SELECT count(*) frames,
       round(avg(w)/1e6, 2) ui_avg_ms,
       round(max(w)/1e6, 2) ui_max_ms,
       sum(CASE WHEN w > 16666667 THEN 1 ELSE 0 END) ui_over_16ms
FROM (SELECT (SELECT max(s2.ts + s2.dur) - b.ts
              FROM slice s2
              JOIN thread_track tt2 ON s2.track_id = tt2.id
              JOIN thread th2 ON th2.utid = tt2.utid
              WHERE th2.name LIKE '%ui%' AND s2.ts >= b.ts
                AND s2.ts < coalesce(b.next_ts, b.ts + 16666667)) w
      FROM b);
```

Uses `max(end)` not `sum(dur)` because Perfetto slices nest; summing double
counts.

### 2. Raster thread cost

```sql
SELECT count(*) draws,
       round(avg(dur)/1e6, 2) avg_ms,
       round(max(dur)/1e6, 2) max_ms,
       sum(CASE WHEN dur > 16666667 THEN 1 ELSE 0 END) over_16ms
FROM slice WHERE name = 'GPURasterizer::Draw';
```

### 3. Worst individual frames

```sql
SELECT round(s.ts/1e6, 2) ts_ms, round(s.dur/1e6, 2) dur_ms, th.name thread
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread th ON th.utid = tt.utid
WHERE s.name IN ('GPURasterizer::Draw', 'Animator::Render')
ORDER BY s.dur DESC
LIMIT 20;
```

### 4. Pipeline back-pressure (a frame was already in flight)

```sql
SELECT count(*) pipeline_full_events FROM slice WHERE name = 'PipelineFull';
```

Any non-zero count means the UI thread produced frames faster than Raster could
consume them — treat Raster as the suspect even if UI slices look short.

## Reading the result

| Observation | Conclusion | Next thing to look at |
|---|---|---|
| `ui_over_16ms` > 0, raster normal | Dart/Widget work too heavy | `Animator::Render` children, biggest `Framework Workload` slices |
| `over_16ms` > 0 on raster, UI normal | GPU/shader bound | Impeller shader compile, large images, `GPURasterizer::Draw` children |
| Both over, `PipelineFull` > 0 | Raster is the bottleneck | fix raster first, UI numbers are inflated by back-pressure |
| Both under 16ms but user sees stutter | Not a frame cost problem | check platform thread, `1.platform`, vsync/missed callbacks |

Vsync budget: substitute 8333333 for 16666667 when the display is 120Hz.

Event names above are hard-coded in the Flutter engine
(`engine/src/flutter/shell/common/animator.cc`, `rasterizer.cc`), so they are
stable across versions. If a query returns zero rows, list what exists first:

```sql
SELECT name, count(*) FROM slice GROUP BY name ORDER BY 2 DESC LIMIT 40;
```

## Limits

- Thresholds assume 60Hz unless you change the constant.
- Impeller and Skia produce different child slices under `GPURasterizer::Draw`;
  do not compare captures across the two backends.
- Debug-mode builds are not representative. Profile or release only.

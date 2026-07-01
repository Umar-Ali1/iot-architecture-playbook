# 05 — Frontend Rendering Architecture

**The problem:** Render 50,000+ interactive data points at 60fps in the browser.  
**The constraint:** Users expect to zoom, pan, and hover across the full dataset without lag.  
**The solution:** Canvas-based rendering with a specific data pipeline designed to avoid re-renders.

---

## Why SVG Failed

The first prototype used Recharts — React's most popular charting library. It is SVG-based.

SVG renders each data point as a DOM element. 50,000 data points = 50,000 DOM elements. Browsers handle this, but with consequences:

- Initial render: 2,400ms on mid-range hardware
- Pan gesture: perceptible lag (~80ms frame time, well below 60fps)
- Zoom: 3-5 frame drop, visible stutter
- Memory: ~400MB heap for the chart component alone

The SVG approach works for dashboards with hundreds of data points. It doesn't work for 50,000+.

**Other SVG libraries evaluated:** Chart.js (SVG mode), Nivo, Victory. Same root cause — SVG DOM node count scales linearly with data points.

---

## Why Canvas Works

Canvas renders everything to a bitmap. One `<canvas>` element, regardless of data volume. The browser has nothing to diff, no DOM nodes to manage, no layout to recompute.

**ECharts in Canvas mode, 50,000 points:**
- Initial render: 180ms
- Pan gesture: 16ms frame time (60fps)
- Zoom: smooth, no visible drops
- Memory: ~45MB heap

The tradeoff: Canvas content is not in the DOM, so accessibility and text selection don't work. For a data analytics dashboard, this is acceptable.

---

## The Data Pipeline

Getting 50,000 points from ClickHouse to a 60fps chart without stuttering required more than just picking ECharts. The full pipeline:

```
ClickHouse (raw ticks)
    ↓ query_candles() — server-side aggregation to chosen interval
Django API (pre-aggregated candles)
    ↓ JSON over HTTP (or WebSocket push for live updates)
Next.js (App Router)
    ↓ useSWR with dedupe — prevents duplicate fetches across components
    ↓ Web Worker — transforms raw API response off the main thread
ECharts — dataset API, not series.data
    ↓ Canvas renderer
60fps chart
```

**Two decisions that matter most:**

### 1. Aggregation happens server-side, not client-side

An early version fetched raw ticks from the API and downsampled in the browser using LTTB (Largest-Triangle-Three-Buckets algorithm). The visual result was good — LTTB is the right downsampling algorithm for time-series. But fetching 50,000 raw ticks over the network added 800-1200ms of load time before any rendering happened.

The correct approach: ClickHouse aggregates to the requested interval on the server. The client receives exactly as many data points as it will render — no more. A 1-hour interval view of 90 days returns 2,160 rows. A 1-minute view of 24 hours returns 1,440 rows. Network payload size stays proportional to what's visible, not the raw dataset size.

### 2. Data transformation runs in a Web Worker

JSON parsing + timestamp conversion + number formatting for 10,000+ rows blocks the main thread for 40-80ms. Users feel this as a flash of unresponsiveness when the chart updates.

Moving the transformation to a Web Worker (via `comlink`) keeps the main thread free during data processing. The chart receives a pre-formatted Float64Array — no further transformation needed at render time.

```typescript
// worker.ts — runs off main thread
import { expose } from "comlink";

export const transformCandles = (raw: RawCandle[]): ChartDataset => {
  const times   = new Float64Array(raw.length);
  const opens   = new Float64Array(raw.length);
  const highs   = new Float64Array(raw.length);
  const lows    = new Float64Array(raw.length);
  const closes  = new Float64Array(raw.length);
  const volumes = new Float64Array(raw.length);

  for (let i = 0; i < raw.length; i++) {
    times[i]   = new Date(raw[i].ts_bucket).getTime();
    opens[i]   = raw[i].open;
    highs[i]   = raw[i].high;
    lows[i]    = raw[i].low;
    closes[i]  = raw[i].close;
    volumes[i] = raw[i].volume;
  }

  return { times, opens, highs, lows, closes, volumes };
};

expose({ transformCandles });
```

TypedArrays (Float64Array) rather than plain JS arrays: ECharts reads typed arrays ~2x faster than object arrays for large datasets.

---

## ECharts Configuration Decisions

**`renderer: "canvas"`** — explicit. The default is SVG in some ECharts builds.

**`progressive: 2000` + `progressiveThreshold: 3000`** — ECharts renders large datasets in progressive batches. Without this, a 50,000-point chart blocks the thread for the entire render. With it, the chart appears within one frame and fills in progressively — users see something immediately.

**`dataset` API over `series.data`** — ECharts' dataset API allows multiple series to share the same data source without duplication. For a candlestick + volume chart sharing the same OHLCV data, this halves the memory footprint of the chart component.

**`large: true`** on the series — enables ECharts' internal large-data optimisation mode. Disables some interactive features (individual point hover) in exchange for rendering throughput. The tradeoff is correct for 50,000+ points — per-point hover isn't useful at that density anyway.

---

## What Didn't Work

**Virtualization (react-window style):** Virtualising chart data — only rendering what's in the visible viewport — is a natural instinct. It works for lists. It doesn't work for charts: zooming and panning require data outside the current viewport to be available immediately. Virtualizing chart data caused visible gaps during fast pan gestures.

**WebGL (via PixiJS):** Evaluated briefly. Faster than Canvas at extreme data volumes (500,000+). The integration complexity with React and the debugging overhead weren't justified for 50,000 points where Canvas performed adequately.

**Downsampling in the browser:** See above. Always prefer server-side aggregation. Browser-side downsampling adds latency before rendering begins and creates a confusing architecture where the client is doing database work.

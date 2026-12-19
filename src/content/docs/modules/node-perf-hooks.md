---
title: "node:perf_hooks"
description: "Node-compatible high-resolution timing and performance measurement utilities (`node:perf_hooks`)."
---

Node-compatible high-resolution timing and performance measurement utilities
(`node:perf_hooks`).

Available in `vjs` and `vjs-lite`. Enabled by default unless
`--no-node-compat` is passed. `monitorEventLoopDelay` requires the timers
feature; in timer-less builds its `enable()` throws
`ERR_NOT_IMPLEMENTED`.

<div class="vael-api-header-card">
  <div class="vael-api-header-row">
    <span class="vael-api-spec"><code>import ... from "node:perf_hooks"</code></span>
    <div class="vael-api-pills"><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span> <span class="vael-pill vael-pill-v8">vjs (V8)</span> <span class="vael-pill vael-pill-lite">vjs-lite (QuickJS)</span></div>
  </div>
  <div class="vael-api-feature"><strong>Cargo feature:</strong> <code>node-compat</code> (enabled by default; disable with <code>--no-node-compat</code>)</div>
  <div class="vael-api-note"><code>monitorEventLoopDelay</code> is V8-only (<code>vjs</code>). <code>performance</code>, <code>PerformanceEntry</code>, <code>PerformanceMark</code>, <code>PerformanceMeasure</code>, <code>PerformanceObserver</code>, and <code>constants</code> run on both <code>vjs</code> and <code>vjs-lite</code>.</div>
</div>

## Example

```ts
import { performance, PerformanceObserver } from "node:perf_hooks";

const obs = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.duration);
  }
});
obs.observe({ entryTypes: ["measure"] });
performance.mark("start");
performance.mark("end");
performance.measure("work", "start", "end");
```

<div class="vael-api-toc">
<div class="vael-api-toc-title">API Symbols</div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Functions (6)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#createhistogram"><div class="vael-api-toc-name"><code>createHistogram</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Create an HDR-style histogram for integer samples.</div></a>
<a class="vael-api-toc-item" href="#createslidingwindowhistogram"><div class="vael-api-toc-name"><code>createSlidingWindowHistogram</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Create a sliding-chunk histogram over a ring of <code>chunks</code>.</div></a>
<a class="vael-api-toc-item" href="#eventlooputilization"><div class="vael-api-toc-name"><code>eventLoopUtilization</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Return measured event-loop utilization counters, optionally as deltas from a previous result.</div></a>
<a class="vael-api-toc-item" href="#importhistogram"><div class="vael-api-toc-name"><code>importHistogram</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Import a histogram previously produced by <code>Histogram.export()</code>. Experimental.</div></a>
<a class="vael-api-toc-item" href="#timerify"><div class="vael-api-toc-name"><code>timerify</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Wrap <code>fn</code> so connected <code>function</code> observers receive timing entries.</div></a>
<a class="vael-api-toc-item" href="#monitoreventloopdelay"><div class="vael-api-toc-name"><code>monitorEventLoopDelay</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Create an event-loop delay histogram monitor (<code>vjs</code> only).</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Classes (7)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#performanceobserverentrylist"><div class="vael-api-toc-name"><code>PerformanceObserverEntryList</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">List of <code>PerformanceEntry</code> records delivered to a <code>PerformanceObserver</code> callback.</div></a>
<a class="vael-api-toc-item" href="#performanceentry"><div class="vael-api-toc-name"><code>PerformanceEntry</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Base performance timeline entry record.</div></a>
<a class="vael-api-toc-item" href="#performancemark"><div class="vael-api-toc-name"><code>PerformanceMark</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Performance timeline mark created by <code>performance.mark()</code>.</div></a>
<a class="vael-api-toc-item" href="#performancemeasure"><div class="vael-api-toc-name"><code>PerformanceMeasure</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Performance timeline duration measurement created by <code>performance.measure()</code>.</div></a>
<a class="vael-api-toc-item" href="#performanceobserver"><div class="vael-api-toc-name"><code>PerformanceObserver</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Observer receiving notifications as new <code>PerformanceEntry</code> records are added to the timeline.</div></a>
<a class="vael-api-toc-item" href="#performance"><div class="vael-api-toc-name"><code>Performance</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Performance measurement interface exposed as <code>perf_hooks.performance</code>.</div></a>
<a class="vael-api-toc-item" href="#performanceresourcetiming"><div class="vael-api-toc-name"><code>PerformanceResourceTiming</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Resource timing timeline entry.</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Interfaces (14)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#performancemarkoptions"><div class="vael-api-toc-name"><code>PerformanceMarkOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Options accepted by <code>performance.mark()</code> and <code>new PerformanceMark()</code>.</div></a>
<a class="vael-api-toc-item" href="#performancemeasureoptions"><div class="vael-api-toc-name"><code>PerformanceMeasureOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Options accepted by <code>performance.measure()</code>.</div></a>
<a class="vael-api-toc-item" href="#performanceobserverobserveoptions"><div class="vael-api-toc-name"><code>PerformanceObserverObserveOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Subscription options accepted by <code>PerformanceObserver.observe()</code>.</div></a>
<a class="vael-api-toc-item" href="#performanceconstants"><div class="vael-api-toc-name"><code>PerformanceConstants</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Numeric constants exposed on <code>perf_hooks.constants</code>.</div></a>
<a class="vael-api-toc-item" href="#eventlooputilization-1"><div class="vael-api-toc-name"><code>EventLoopUtilization</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Event-loop utilization counters returned by <code>eventLoopUtilization()</code>.</div></a>
<a class="vael-api-toc-item" href="#nodetiming"><div class="vael-api-toc-name"><code>NodeTiming</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Node process timing entry exposed as <code>performance.nodeTiming</code>.</div></a>
<a class="vael-api-toc-item" href="#resourcetiminginfo"><div class="vael-api-toc-name"><code>ResourceTimingInfo</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Entry-info object accepted by <code>performance.markResourceTiming()</code>.</div></a>
<a class="vael-api-toc-item" href="#createhistogramoptions"><div class="vael-api-toc-name"><code>CreateHistogramOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Options accepted by <code>createHistogram()</code>.</div></a>
<a class="vael-api-toc-item" href="#timerifyoptions"><div class="vael-api-toc-name"><code>TimerifyOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Options accepted by <code>timerify()</code>.</div></a>
<a class="vael-api-toc-item" href="#histogram"><div class="vael-api-toc-name"><code>Histogram</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">HDR-style histogram returned by <code>createHistogram()</code> and chunk snapshots.</div></a>
<a class="vael-api-toc-item" href="#slidingwindowhistogramoptions"><div class="vael-api-toc-name"><code>SlidingWindowHistogramOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Options accepted by <code>createSlidingWindowHistogram()</code>. Exactly one of <code>chunkDuration</code> / <code>recordsPerChunk</code> is required.</div></a>
<a class="vael-api-toc-item" href="#slidingwindowhistogram"><div class="vael-api-toc-name"><code>SlidingWindowHistogram</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Sliding-chunk histogram; <code>snapshot()</code> merges the retained chunks.</div></a>
<a class="vael-api-toc-item" href="#eventloopdelaymonitoroptions"><div class="vael-api-toc-name"><code>EventLoopDelayMonitorOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Options accepted by <code>monitorEventLoopDelay()</code>.</div></a>
<a class="vael-api-toc-item" href="#intervalhistogram"><div class="vael-api-toc-name"><code>IntervalHistogram</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Histogram recording event-loop scheduling delay samples in nanoseconds.</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Type Aliases (1)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#performanceobservercallback"><div class="vael-api-toc-name"><code>PerformanceObserverCallback</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Callback invoked by a <code>PerformanceObserver</code> when new entries are recorded.</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Constants (2)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#constants-1"><div class="vael-api-toc-name"><code>constants</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Performance GC and entry-type constants.</div></a>
<a class="vael-api-toc-item" href="#performance-1"><div class="vael-api-toc-name"><code>performance</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">High-resolution performance measurement API.</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Default Export (1)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#default-export-1"><div class="vael-api-toc-name"><code>default export</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Default export object providing the <code>node:perf_hooks</code> API.</div></a>
</div></div>
</div>

## Functions

### createHistogram

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> createHistogram(options?: <a class="vael-type-link" href="#createhistogramoptions">CreateHistogramOptions</a>): <a class="vael-type-link" href="#histogram">Histogram</a>;</code></pre>

Create an HDR-style histogram for integer samples.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#createhistogramoptions">CreateHistogramOptions</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#histogram">Histogram</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
 import { createHistogram } from "node:perf_hooks";
 const histogram = createHistogram({ min: 0, max: 1000000 });
 histogram.record(7);
 console.log(histogram.mean);
 ```

### createSlidingWindowHistogram

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> createSlidingWindowHistogram(options: <a class="vael-type-link" href="#slidingwindowhistogramoptions">SlidingWindowHistogramOptions</a>): <a class="vael-type-link" href="#slidingwindowhistogram">SlidingWindowHistogram</a>;</code></pre>

Create a sliding-chunk histogram over a ring of `chunks`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>options</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#slidingwindowhistogramoptions">SlidingWindowHistogramOptions</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#slidingwindowhistogram">SlidingWindowHistogram</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
 import { createSlidingWindowHistogram } from "node:perf_hooks";
 const sliding = createSlidingWindowHistogram({ chunks: 3, recordsPerChunk: 10 });
 sliding.record(42);
 console.log(sliding.snapshot().count);
 ```

### eventLoopUtilization

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> eventLoopUtilization(previous?: <a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a>): <a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a>;</code></pre>

Return measured event-loop utilization counters, optionally as deltas
from a previous result.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>previous</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
 import { eventLoopUtilization } from "node:perf_hooks";
 const before = eventLoopUtilization();
 console.log(eventLoopUtilization(before).utilization);
 ```

### importHistogram

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> importHistogram(data: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array" target="_blank" rel="noopener">Uint8Array</a>): <a class="vael-type-link" href="#histogram">Histogram</a>;</code></pre>

Import a histogram previously produced by `Histogram.export()`.
Experimental.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>data</code></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array" target="_blank" rel="noopener">Uint8Array</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#histogram">Histogram</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
 import { createHistogram, importHistogram } from "node:perf_hooks";
 const histogram = createHistogram();
 histogram.record(7);
 const restored = importHistogram(histogram.export());
 console.log(restored.mean);
 ```

### timerify

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> timerify&lt;F <span class="vael-tok-kw">extends</span> (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;(fn: F, options?: <a class="vael-type-link" href="#timerifyoptions">TimerifyOptions</a>): F;</code></pre>

Wrap `fn` so connected `function` observers receive timing entries.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>fn</code></td><td><code class="vael-type-inline">F</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#timerifyoptions">TimerifyOptions</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">F</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { timerify } from "node:perf_hooks";
const timed = timerify(() => 42);
console.log(timed());
```

### monitorEventLoopDelay

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> monitorEventLoopDelay(options?: <a class="vael-type-link" href="#eventloopdelaymonitoroptions">EventLoopDelayMonitorOptions</a>): <a class="vael-type-link" href="#intervalhistogram">IntervalHistogram</a>;</code></pre>

Create an event-loop delay histogram monitor (`vjs` only).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#eventloopdelaymonitoroptions">EventLoopDelayMonitorOptions</a></code></td><td>Optional sampling resolution configuration.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#intervalhistogram">IntervalHistogram</a></code> — An <code>IntervalHistogram</code> monitor (call <code>.enable()</code> to begin sampling).</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { monitorEventLoopDelay } from "node:perf_hooks";

const h = monitorEventLoopDelay({ resolution: 10 });
h.enable();
console.log(h.mean, h.max);
h.disable();
```

## Classes

### PerformanceObserverEntryList

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">class</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">class</span> PerformanceObserverEntryList {
  getEntries(): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];
  getEntriesByName(name: <span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">type</span>?: <span class="vael-tok-kw">string</span>): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];
  getEntriesByType(<span class="vael-tok-kw">type</span>: <span class="vael-tok-kw">string</span>): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];
}</code></pre>

List of `PerformanceEntry` records delivered to a `PerformanceObserver` callback.

<div class="vael-api-sublabel">Methods</div>

#### PerformanceObserverEntryList.getEntries

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>getEntries(): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];</code></pre>

Return all observed entries in chronological order.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[]</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { PerformanceObserver } from "node:perf_hooks";

const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.duration);
  }
});
observer.observe({ entryTypes: ["mark"] });
```

#### PerformanceObserverEntryList.getEntriesByName

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>getEntriesByName(name: <span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">type</span>?: <span class="vael-tok-kw">string</span>): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];</code></pre>

Return observed entries matching `name` and optional `type`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>type</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[]</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { PerformanceObserver } from "node:perf_hooks";

const observer = new PerformanceObserver((list) => {
  const matches = list.getEntriesByName("init", "mark");
  console.log(matches.length);
});
observer.observe({ entryTypes: ["mark"] });
```

#### PerformanceObserverEntryList.getEntriesByType

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>getEntriesByType(<span class="vael-tok-kw">type</span>: <span class="vael-tok-kw">string</span>): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];</code></pre>

Return observed entries matching `type`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>type</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[]</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { PerformanceObserver } from "node:perf_hooks";

const observer = new PerformanceObserver((list) => {
  const measures = list.getEntriesByType("measure");
  console.log(measures.length);
});
observer.observe({ entryTypes: ["measure"] });
```

### PerformanceEntry

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">class</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">class</span> PerformanceEntry {
  <span class="vael-tok-kw">readonly</span> name: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> entryType: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> startTime: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> duration: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> detail: <span class="vael-tok-kw">unknown</span>;
  toJSON(): {
      name: <span class="vael-tok-kw">string</span>;
      entryType: <span class="vael-tok-kw">string</span>;
      startTime: <span class="vael-tok-kw">number</span>;
      duration: <span class="vael-tok-kw">number</span>;
      detail?: <span class="vael-tok-kw">unknown</span>;
    };
}</code></pre>

Base performance timeline entry record.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>name</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Entry name.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>entryType</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Entry category (for example <code>&quot;mark&quot;</code> or <code>&quot;measure&quot;</code>).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>startTime</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>High-resolution start time in milliseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>duration</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Elapsed duration in milliseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>detail</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></td><td>User-supplied detail payload (<code>null</code> when none was given).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### PerformanceEntry.toJSON

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>toJSON(): {
  name: <span class="vael-tok-kw">string</span>;
  entryType: <span class="vael-tok-kw">string</span>;
  startTime: <span class="vael-tok-kw">number</span>;
  duration: <span class="vael-tok-kw">number</span>;
  detail?: <span class="vael-tok-kw">unknown</span>;
};</code></pre>

Return a plain JSON-serializable representation of this entry.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">{
      name: <span class="vael-tok-kw">string</span>;
      entryType: <span class="vael-tok-kw">string</span>;
      startTime: <span class="vael-tok-kw">number</span>;
      duration: <span class="vael-tok-kw">number</span>;
      detail?: <span class="vael-tok-kw">unknown</span>;
    }</code> — Entry summary object.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";

const mark = performance.mark("checkpoint");
console.log(JSON.stringify(mark.toJSON()));
```

### PerformanceMark

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">class</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">class</span> PerformanceMark <span class="vael-tok-kw">extends</span> <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a> {
  <span class="vael-tok-kw">override</span> <span class="vael-tok-kw">readonly</span> entryType: <span class="vael-tok-str">&quot;mark&quot;</span>;
  <span class="vael-tok-kw">override</span> <span class="vael-tok-kw">readonly</span> duration: <span class="vael-tok-num">0</span>;
  <span class="vael-tok-kw">constructor</span>(name: <span class="vael-tok-kw">string</span>, options?: <a class="vael-type-link" href="#performancemarkoptions">PerformanceMarkOptions</a>);
}</code></pre>

Performance timeline mark created by `performance.mark()`.

<div class="vael-api-sublabel">Constructor</div>
<pre class="vael-sig"><code><span class="vael-tok-kw">constructor</span>(name: <span class="vael-tok-kw">string</span>, options?: <a class="vael-type-link" href="#performancemarkoptions">PerformanceMarkOptions</a>);</code></pre>

Construct a `PerformanceMark`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Mark identifier.</td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#performancemarkoptions">PerformanceMarkOptions</a></code></td><td>Optional mark timestamp and detail payload.</td></tr></tbody></table></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { PerformanceMark } from "node:perf_hooks";

const mark = new PerformanceMark("task:start", { detail: { step: 1 } });
console.log(mark.name, mark.entryType, mark.detail);
```

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>entryType</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-str">&quot;mark&quot;</span></code></td><td>Always <code>&quot;mark&quot;</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>duration</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-num">0</span></code></td><td>Always <code>0</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### PerformanceMeasure

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">class</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">class</span> PerformanceMeasure <span class="vael-tok-kw">extends</span> <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a> {
  <span class="vael-tok-kw">override</span> <span class="vael-tok-kw">readonly</span> entryType: <span class="vael-tok-str">&quot;measure&quot;</span>;
}</code></pre>

Performance timeline duration measurement created by `performance.measure()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>entryType</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-str">&quot;measure&quot;</span></code></td><td>Always <code>&quot;measure&quot;</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### PerformanceObserver

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">class</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">class</span> PerformanceObserver {
  <span class="vael-tok-kw">static</span> <span class="vael-tok-kw">readonly</span> supportedEntryTypes: <span class="vael-tok-kw">readonly</span> <span class="vael-tok-kw">string</span>[];
  <span class="vael-tok-kw">constructor</span>(callback: <a class="vael-type-link" href="#performanceobservercallback">PerformanceObserverCallback</a>);
  observe(options: <a class="vael-type-link" href="#performanceobserverobserveoptions">PerformanceObserverObserveOptions</a>): <span class="vael-tok-kw">void</span>;
  disconnect(): <span class="vael-tok-kw">void</span>;
  takeRecords(): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];
}</code></pre>

Observer receiving notifications as new `PerformanceEntry` records are
added to the timeline.

<div class="vael-api-sublabel">Constructor</div>
<pre class="vael-sig"><code><span class="vael-tok-kw">constructor</span>(callback: <a class="vael-type-link" href="#performanceobservercallback">PerformanceObserverCallback</a>);</code></pre>

Construct a `PerformanceObserver`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>callback</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#performanceobservercallback">PerformanceObserverCallback</a></code></td><td>Callback invoked with matching performance entries.</td></tr></tbody></table></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { PerformanceObserver } from "node:perf_hooks";

const observer = new PerformanceObserver((list) => {
  console.log(list.getEntries().length);
});
observer.observe({ entryTypes: ["measure"] });
```

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>supportedEntryTypes</code> <span class="vael-pill vael-pill-kind">static</span> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">readonly</span> <span class="vael-tok-kw">string</span>[]</code></td><td>List of entry types supported by this runtime.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### PerformanceObserver.observe

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>observe(options: <a class="vael-type-link" href="#performanceobserverobserveoptions">PerformanceObserverObserveOptions</a>): <span class="vael-tok-kw">void</span>;</code></pre>

Begin observing entries matching `options`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>options</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#performanceobserverobserveoptions">PerformanceObserverObserveOptions</a></code></td><td>Entry type filter and buffering configuration.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { PerformanceObserver, performance } from "node:perf_hooks";

const observer = new PerformanceObserver((list) => {
  console.log(list.getEntries().map((e) => e.name));
});
observer.observe({ type: "mark", buffered: true });
performance.mark("ready");
```

#### PerformanceObserver.disconnect

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>disconnect(): <span class="vael-tok-kw">void</span>;</code></pre>

Stop receiving performance entry notifications.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { PerformanceObserver } from "node:perf_hooks";

const observer = new PerformanceObserver(() => {});
observer.observe({ entryTypes: ["mark"] });
observer.disconnect();
```

#### PerformanceObserver.takeRecords

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>takeRecords(): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];</code></pre>

Drain and return any queued entries not yet delivered to the callback.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[]</code> — Array of buffered <code>PerformanceEntry</code> items.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { PerformanceObserver, performance } from "node:perf_hooks";

const observer = new PerformanceObserver(() => {});
observer.observe({ entryTypes: ["mark"] });
performance.mark("queued");
const pending = observer.takeRecords();
console.log(pending.length);
```

### Performance

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">class</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">class</span> Performance {
  onresourcetimingbufferfull: ((<span class="vael-tok-kw">this</span>: <a class="vael-type-link" href="#performance">Performance</a>, event: { <span class="vael-tok-kw">type</span>: <span class="vael-tok-kw">string</span> }) =&gt; <span class="vael-tok-kw">unknown</span>) | <span class="vael-tok-kw">null</span>;
  <span class="vael-tok-kw">readonly</span> nodeTiming: <a class="vael-type-link" href="#nodetiming">NodeTiming</a>;
  <span class="vael-tok-kw">readonly</span> timeOrigin: <span class="vael-tok-kw">number</span>;
  now(): <span class="vael-tok-kw">number</span>;
  mark(name: <span class="vael-tok-kw">string</span>, options?: <a class="vael-type-link" href="#performancemarkoptions">PerformanceMarkOptions</a>): <a class="vael-type-link" href="#performancemark">PerformanceMark</a>;
  measure(
      name: <span class="vael-tok-kw">string</span>,
      startOrMeasureOptions?: <span class="vael-tok-kw">string</span> | <a class="vael-type-link" href="#performancemeasureoptions">PerformanceMeasureOptions</a>,
      endMark?: <span class="vael-tok-kw">string</span>,
    ): <a class="vael-type-link" href="#performancemeasure">PerformanceMeasure</a>;
  clearMarks(name?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
  clearMeasures(name?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
  getEntries(): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];
  getEntriesByName(name: <span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">type</span>?: <span class="vael-tok-kw">string</span>): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];
  getEntriesByType(<span class="vael-tok-kw">type</span>: <span class="vael-tok-kw">string</span>): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];
  timerify&lt;F <span class="vael-tok-kw">extends</span> (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;(fn: F, options?: <a class="vael-type-link" href="#timerifyoptions">TimerifyOptions</a>): F;
  eventLoopUtilization(previous?: <a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a>): <a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a>;
  clearResourceTimings(): <span class="vael-tok-kw">void</span>;
  markResourceTiming(
      entryInfo: <a class="vael-type-link" href="#resourcetiminginfo">ResourceTimingInfo</a>,
      startTime?: <span class="vael-tok-kw">number</span>,
      duration?: <span class="vael-tok-kw">number</span>,
      initiatorType?: <span class="vael-tok-kw">string</span>,
      deliveryType?: <span class="vael-tok-kw">string</span>,
      nextHopProtocol?: <span class="vael-tok-kw">string</span>,
      transferSize?: <span class="vael-tok-kw">number</span>,
      encodedBodySize?: <span class="vael-tok-kw">number</span>,
      decodedBodySize?: <span class="vael-tok-kw">number</span>,
    ): <a class="vael-type-link" href="#performanceresourcetiming">PerformanceResourceTiming</a>;
  setResourceTimingBufferSize(size: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;
  toJSON(): { nodeTiming: <a class="vael-type-link" href="#nodetiming">NodeTiming</a>; timeOrigin: <span class="vael-tok-kw">number</span>; eventLoopUtilization: <a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a> };
}</code></pre>

Performance measurement interface exposed as `perf_hooks.performance`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>onresourcetimingbufferfull</code> </td><td><code class="vael-type-inline">((<span class="vael-tok-kw">this</span>: <a class="vael-type-link" href="#performance">Performance</a>, event: { <span class="vael-tok-kw">type</span>: <span class="vael-tok-kw">string</span> }) =&gt; <span class="vael-tok-kw">unknown</span>) | <span class="vael-tok-kw">null</span></code></td><td>Resource-timing buffer-full handler (<code>null</code> until assigned).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>nodeTiming</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#nodetiming">NodeTiming</a></code></td><td>Node process timing details (<code>nodeTiming</code> entry).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>timeOrigin</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>High-resolution Unix epoch origin timestamp in milliseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### Performance.now

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>now(): <span class="vael-tok-kw">number</span>;</code></pre>

Return current high-resolution monotonic timestamp in milliseconds.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";

const t0 = performance.now();
const t1 = performance.now();
console.log(t1 - t0);
```

#### Performance.mark

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>mark(name: <span class="vael-tok-kw">string</span>, options?: <a class="vael-type-link" href="#performancemarkoptions">PerformanceMarkOptions</a>): <a class="vael-type-link" href="#performancemark">PerformanceMark</a>;</code></pre>

Record a named timestamp mark in the performance timeline.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#performancemarkoptions">PerformanceMarkOptions</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performancemark">PerformanceMark</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";

const mark = performance.mark("db:start", { detail: { query: "SELECT 1" } });
console.log(mark.startTime);
```

#### Performance.measure

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>measure(
  name: <span class="vael-tok-kw">string</span>,
  startOrMeasureOptions?: <span class="vael-tok-kw">string</span> | <a class="vael-type-link" href="#performancemeasureoptions">PerformanceMeasureOptions</a>,
  endMark?: <span class="vael-tok-kw">string</span>,
): <a class="vael-type-link" href="#performancemeasure">PerformanceMeasure</a>;</code></pre>

Record a duration measurement between marks or timestamps.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>startOrMeasureOptions</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <a class="vael-type-link" href="#performancemeasureoptions">PerformanceMeasureOptions</a></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>endMark</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performancemeasure">PerformanceMeasure</a></code></div></div>

<div class="vael-api-sublabel">Examples</div>

```ts
import { performance } from "node:perf_hooks";

performance.mark("a");
performance.mark("b");
const entry = performance.measure("a-to-b", "a", "b");
console.log(entry.duration);
```

```ts
import { performance } from "node:perf_hooks";

const start = performance.now();
const entry = performance.measure("explicit", { start, duration: 12.5 });
console.log(entry.duration); // 12.5
```

#### Performance.clearMarks

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>clearMarks(name?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Remove named mark(s) or all marks from the timeline.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";

performance.mark("temp");
performance.clearMarks("temp");
```

#### Performance.clearMeasures

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>clearMeasures(name?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Remove named measure(s) or all measures from the timeline.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";

performance.measure("op");
performance.clearMeasures("op");
```

#### Performance.getEntries

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>getEntries(): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];</code></pre>

Return all recorded entries in chronological order.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[]</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";

performance.mark("step-1");
console.log(performance.getEntries().length);
```

#### Performance.getEntriesByName

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>getEntriesByName(name: <span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">type</span>?: <span class="vael-tok-kw">string</span>): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];</code></pre>

Return recorded entries matching `name` and optional `type`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>type</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[]</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";

performance.mark("render");
console.log(performance.getEntriesByName("render", "mark").length);
```

#### Performance.getEntriesByType

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>getEntriesByType(<span class="vael-tok-kw">type</span>: <span class="vael-tok-kw">string</span>): <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[];</code></pre>

Return recorded entries matching `type`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>type</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>[]</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";

performance.mark("boot");
console.log(performance.getEntriesByType("mark").length);
```

#### Performance.timerify

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>timerify&lt;F <span class="vael-tok-kw">extends</span> (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;(fn: F, options?: <a class="vael-type-link" href="#timerifyoptions">TimerifyOptions</a>): F;</code></pre>

Wrap `fn` so connected `function` observers receive timing entries.
Entries are delivered to observers only (never stored in the timeline)
and no work happens when no `function` observer is connected.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>fn</code></td><td><code class="vael-type-inline">F</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#timerifyoptions">TimerifyOptions</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">F</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";
const timed = performance.timerify(() => 42);
console.log(timed());
```

#### Performance.eventLoopUtilization

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>eventLoopUtilization(previous?: <a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a>): <a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a>;</code></pre>

Return measured event-loop utilization counters, optionally as deltas
from a previous `eventLoopUtilization()` result.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>previous</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";
const before = performance.eventLoopUtilization();
console.log(performance.eventLoopUtilization(before));
```

#### Performance.clearResourceTimings

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>clearResourceTimings(): <span class="vael-tok-kw">void</span>;</code></pre>

Remove all resource entries from the timeline.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";
performance.clearResourceTimings();
console.log(performance.getEntriesByType("resource").length);
```

#### Performance.markResourceTiming

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>markResourceTiming(
  entryInfo: <a class="vael-type-link" href="#resourcetiminginfo">ResourceTimingInfo</a>,
  startTime?: <span class="vael-tok-kw">number</span>,
  duration?: <span class="vael-tok-kw">number</span>,
  initiatorType?: <span class="vael-tok-kw">string</span>,
  deliveryType?: <span class="vael-tok-kw">string</span>,
  nextHopProtocol?: <span class="vael-tok-kw">string</span>,
  transferSize?: <span class="vael-tok-kw">number</span>,
  encodedBodySize?: <span class="vael-tok-kw">number</span>,
  decodedBodySize?: <span class="vael-tok-kw">number</span>,
): <a class="vael-type-link" href="#performanceresourcetiming">PerformanceResourceTiming</a>;</code></pre>

Record a resource timing entry from `entryInfo`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>entryInfo</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#resourcetiminginfo">ResourceTimingInfo</a></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>startTime</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>duration</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>initiatorType</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>deliveryType</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>nextHopProtocol</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>transferSize</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>encodedBodySize</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>decodedBodySize</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#performanceresourcetiming">PerformanceResourceTiming</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";
const entry = performance.markResourceTiming({ name: "boot", startTime: 0, duration: 5 });
console.log(entry.name);
```

#### Performance.setResourceTimingBufferSize

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>setResourceTimingBufferSize(size: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Bound the number of retained resource entries; oldest entries are
dropped past the limit and `onresourcetimingbufferfull` fires.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>size</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";
performance.setResourceTimingBufferSize(100);
```

#### Performance.toJSON

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>toJSON(): { nodeTiming: <a class="vael-type-link" href="#nodetiming">NodeTiming</a>; timeOrigin: <span class="vael-tok-kw">number</span>; eventLoopUtilization: <a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a> };</code></pre>

Return a JSON representation containing `timeOrigin`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">{ nodeTiming: <a class="vael-type-link" href="#nodetiming">NodeTiming</a>; timeOrigin: <span class="vael-tok-kw">number</span>; eventLoopUtilization: <a class="vael-type-link" href="#eventlooputilization-1">EventLoopUtilization</a> }</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { performance } from "node:perf_hooks";

console.log(performance.toJSON().timeOrigin);
```

### PerformanceResourceTiming

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">class</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">class</span> PerformanceResourceTiming <span class="vael-tok-kw">extends</span> <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a> {
  <span class="vael-tok-kw">readonly</span> initiatorType: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> deliveryType: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> nextHopProtocol: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> transferSize: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> encodedBodySize: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> decodedBodySize: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> serverTiming: <span class="vael-tok-kw">readonly</span> <span class="vael-tok-kw">unknown</span>[];
  <span class="vael-tok-kw">readonly</span> workerStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> fetchStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> domainLookupStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> domainLookupEnd: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> connectStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> connectEnd: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> secureConnectionStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> redirectStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> redirectEnd: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> requestStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> responseStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> responseEnd: <span class="vael-tok-kw">number</span>;
}</code></pre>

Resource timing timeline entry.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>initiatorType</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>deliveryType</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>nextHopProtocol</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>transferSize</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>encodedBodySize</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>decodedBodySize</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>serverTiming</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">readonly</span> <span class="vael-tok-kw">unknown</span>[]</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>workerStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>fetchStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>domainLookupStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>domainLookupEnd</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>connectStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>connectEnd</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>secureConnectionStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>redirectStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>redirectEnd</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>requestStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>responseStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>responseEnd</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

## Interfaces

### PerformanceMarkOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> PerformanceMarkOptions {
  detail?: <span class="vael-tok-kw">unknown</span>;
  startTime?: <span class="vael-tok-kw">number</span>;
}</code></pre>

Options accepted by `performance.mark()` and `new PerformanceMark()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>detail</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></td><td>Arbitrary metadata attached to the mark entry.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>startTime</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Custom high-resolution timestamp in milliseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### PerformanceMeasureOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> PerformanceMeasureOptions {
  detail?: <span class="vael-tok-kw">unknown</span>;
  duration?: <span class="vael-tok-kw">number</span>;
  end?: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span>;
  start?: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span>;
}</code></pre>

Options accepted by `performance.measure()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>detail</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></td><td>Arbitrary metadata attached to the measure entry.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>duration</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Explicit duration in milliseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>end</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span></code></td><td>End timestamp or mark name.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>start</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span></code></td><td>Start timestamp or mark name.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### PerformanceObserverObserveOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> PerformanceObserverObserveOptions {
  entryTypes?: <span class="vael-tok-kw">string</span>[];
  <span class="vael-tok-kw">type</span>?: <span class="vael-tok-kw">string</span>;
  buffered?: <span class="vael-tok-kw">boolean</span>;
}</code></pre>

Subscription options accepted by `PerformanceObserver.observe()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>entryTypes</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span>[]</code></td><td>Array of entry types to observe.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>type</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Single entry type to observe.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>buffered</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Deliver previously buffered entries immediately when <code>true</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### PerformanceConstants

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> PerformanceConstants {
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_MAJOR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_MINOR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_MINOR_MARK_SWEEP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_INCREMENTAL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_WEAKCB: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_FLAGS_NO: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_FLAGS_CONSTRUCT_RETAINED: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_FLAGS_FORCED: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_FLAGS_SYNCHRONOUS_PHANTOM_PROCESSING: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_FLAGS_ALL_AVAILABLE_GARBAGE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> NODE_PERFORMANCE_GC_FLAGS_ALL_EXTERNAL_MEMORY: <span class="vael-tok-kw">number</span>;
}</code></pre>

Numeric constants exposed on `perf_hooks.constants`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>NODE_PERFORMANCE_GC_MAJOR</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Major GC kind constant.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_MINOR</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Minor (scavenge) GC kind constant.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_MINOR_MARK_SWEEP</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Minor mark-sweep GC kind constant.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_INCREMENTAL</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Incremental GC kind constant.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_WEAKCB</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Weak-callback GC kind constant.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_FLAGS_NO</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>No GC flags constant.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_FLAGS_CONSTRUCT_RETAINED</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Retained-memory construct GC flag.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_FLAGS_FORCED</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Forced GC flag.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_FLAGS_SYNCHRONOUS_PHANTOM_PROCESSING</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Synchronous phantom processing GC flag.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_FLAGS_ALL_AVAILABLE_GARBAGE</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>All-available-garbage GC flag.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>NODE_PERFORMANCE_GC_FLAGS_ALL_EXTERNAL_MEMORY</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>All-external-memory GC flag.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### EventLoopUtilization

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> EventLoopUtilization {
  <span class="vael-tok-kw">readonly</span> idle: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> active: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> utilization: <span class="vael-tok-kw">number</span>;
}</code></pre>

Event-loop utilization counters returned by `eventLoopUtilization()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>idle</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Cumulative idle milliseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>active</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Cumulative active (busy) milliseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>utilization</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><code>active / (active + idle)</code>, or <code>0</code> when no time has been measured.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### NodeTiming

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> NodeTiming {
  <span class="vael-tok-kw">readonly</span> name: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> entryType: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> startTime: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> duration: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> nodeStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> v8Start: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> bootstrapComplete: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> environment: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> loopStart: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> loopExit: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> idleTime: <span class="vael-tok-kw">number</span>;
}</code></pre>

Node process timing entry exposed as `performance.nodeTiming`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>name</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>entryType</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>startTime</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>duration</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>nodeStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>v8Start</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>bootstrapComplete</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>environment</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>loopStart</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>loopExit</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>idleTime</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### ResourceTimingInfo

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ResourceTimingInfo {
  <span class="vael-tok-kw">readonly</span> name?: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> initiatorType?: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> startTime?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> duration?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> deliveryType?: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> nextHopProtocol?: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> transferSize?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> encodedBodySize?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> decodedBodySize?: <span class="vael-tok-kw">number</span>;
}</code></pre>

Entry-info object accepted by `performance.markResourceTiming()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>name</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>initiatorType</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>startTime</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>duration</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>deliveryType</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>nextHopProtocol</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>transferSize</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>encodedBodySize</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>decodedBodySize</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### CreateHistogramOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> CreateHistogramOptions {
  <span class="vael-tok-kw">readonly</span> min?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> max?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> figures?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> significantFigures?: <span class="vael-tok-kw">number</span>;
}</code></pre>

Options accepted by `createHistogram()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>min</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>max</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>figures</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>significantFigures</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### TimerifyOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> TimerifyOptions {
  <span class="vael-tok-kw">readonly</span> histogram?: <a class="vael-type-link" href="#histogram">Histogram</a>;
}</code></pre>

Options accepted by `timerify()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>histogram</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#histogram">Histogram</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### Histogram

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> Histogram {
  <span class="vael-tok-kw">readonly</span> min: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> minBigInt: <span class="vael-tok-kw">bigint</span>;
  <span class="vael-tok-kw">readonly</span> max: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> maxBigInt: <span class="vael-tok-kw">bigint</span>;
  <span class="vael-tok-kw">readonly</span> mean: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> stddev: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> count: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> countBigInt: <span class="vael-tok-kw">bigint</span>;
  <span class="vael-tok-kw">readonly</span> exceeds: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> exceedsBigInt: <span class="vael-tok-kw">bigint</span>;
  <span class="vael-tok-kw">readonly</span> skewness: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> kurtosis: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ewmaMean: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ewmaStddev: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ewmaErrorRate: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> percentiles: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map" target="_blank" rel="noopener">Map</a>&lt;<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>&gt;;
  record(value: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">bigint</span>): <span class="vael-tok-kw">void</span>;
  percentile(percentile: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;
  percentileBigInt(percentile: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">bigint</span>;
  reset(): <span class="vael-tok-kw">void</span>;
  snapshot(): <a class="vael-type-link" href="#histogram">Histogram</a>;
  <span class="vael-tok-kw">export</span>(): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array" target="_blank" rel="noopener">Uint8Array</a>;
  cdf(value: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;
  ccdf(value: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;
  countAt(value: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;
  meanCI(): [<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>];
  toJSON(): <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">unknown</span>&gt;;
}</code></pre>

HDR-style histogram returned by `createHistogram()` and chunk snapshots.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>min</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>minBigInt</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">bigint</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>max</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>maxBigInt</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">bigint</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>mean</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>stddev</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>count</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>countBigInt</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">bigint</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>exceeds</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>exceedsBigInt</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">bigint</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>skewness</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>kurtosis</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>ewmaMean</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>ewmaStddev</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>ewmaErrorRate</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>percentiles</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map" target="_blank" rel="noopener">Map</a>&lt;<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>&gt;</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### Histogram.record

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>record(value: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">bigint</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Record one integer sample (`>= 0`).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>value</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">bigint</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(42);
console.log(histogram.count);
```

#### Histogram.percentile

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>percentile(percentile: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;</code></pre>

Return the value at `percentile` (`0 < percentile <= 100`).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>percentile</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
console.log(histogram.percentile(99));
```

#### Histogram.percentileBigInt

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>percentileBigInt(percentile: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">bigint</span>;</code></pre>

BigInt variant of `percentile()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>percentile</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">bigint</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
console.log(histogram.percentileBigInt(99));
```

#### Histogram.reset

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>reset(): <span class="vael-tok-kw">void</span>;</code></pre>

Clear all recorded samples and statistics.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
histogram.reset();
console.log(histogram.count);
```

#### Histogram.snapshot

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>snapshot(): <a class="vael-type-link" href="#histogram">Histogram</a>;</code></pre>

Return an independent snapshot copy of this histogram.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#histogram">Histogram</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
const snap = histogram.snapshot();
console.log(snap.count);
```

#### Histogram.export

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span>(): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array" target="_blank" rel="noopener">Uint8Array</a>;</code></pre>

Export this histogram as opaque bytes for `importHistogram()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array" target="_blank" rel="noopener">Uint8Array</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
const bytes = histogram.export();
console.log(bytes.length);
```

#### Histogram.cdf

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>cdf(value: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;</code></pre>

Fraction of samples less than or equal to `value`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>value</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
console.log(histogram.cdf(10));
```

#### Histogram.ccdf

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>ccdf(value: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;</code></pre>

Fraction of samples greater than `value`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>value</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
console.log(histogram.ccdf(10));
```

#### Histogram.countAt

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>countAt(value: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;</code></pre>

Number of samples falling in the bucket containing `value`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>value</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
console.log(histogram.countAt(10));
```

#### Histogram.meanCI

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>meanCI(): [<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>];</code></pre>

Confidence interval `[low, high]` around the mean.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">[<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>]</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
const [lo, hi] = histogram.meanCI();
console.log(lo, hi);
```

#### Histogram.toJSON

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>toJSON(): <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">unknown</span>&gt;;</code></pre>

JSON representation of the aggregate statistics.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">unknown</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createHistogram } from "node:perf_hooks";
const histogram = createHistogram();
histogram.record(10);
console.log(histogram.toJSON().count);
```

### SlidingWindowHistogramOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> SlidingWindowHistogramOptions {
  <span class="vael-tok-kw">readonly</span> chunks: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> chunkDuration?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> recordsPerChunk?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> min?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> max?: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> significantFigures?: <span class="vael-tok-kw">number</span>;
}</code></pre>

Options accepted by `createSlidingWindowHistogram()`.
Exactly one of `chunkDuration` / `recordsPerChunk` is required.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>chunks</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>chunkDuration</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>recordsPerChunk</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>min</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>max</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>significantFigures</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### SlidingWindowHistogram

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> SlidingWindowHistogram {
  record(value: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">bigint</span>): <span class="vael-tok-kw">void</span>;
  snapshot(): <a class="vael-type-link" href="#histogram">Histogram</a>;
  reset(): <span class="vael-tok-kw">void</span>;
}</code></pre>

Sliding-chunk histogram; `snapshot()` merges the retained chunks.

<div class="vael-api-sublabel">Methods</div>

#### SlidingWindowHistogram.record

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>record(value: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">bigint</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Record one integer sample into the current chunk.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>value</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">bigint</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createSlidingWindowHistogram } from "node:perf_hooks";
const sliding = createSlidingWindowHistogram({ chunks: 3, recordsPerChunk: 10 });
sliding.record(42);
console.log(sliding.snapshot().count);
```

#### SlidingWindowHistogram.snapshot

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>snapshot(): <a class="vael-type-link" href="#histogram">Histogram</a>;</code></pre>

Merge the retained chunks into a `Histogram` snapshot.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#histogram">Histogram</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createSlidingWindowHistogram } from "node:perf_hooks";
const sliding = createSlidingWindowHistogram({ chunks: 3, recordsPerChunk: 10 });
sliding.record(42);
console.log(sliding.snapshot().mean);
```

#### SlidingWindowHistogram.reset

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>reset(): <span class="vael-tok-kw">void</span>;</code></pre>

Clear all chunks.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { createSlidingWindowHistogram } from "node:perf_hooks";
const sliding = createSlidingWindowHistogram({ chunks: 3, recordsPerChunk: 10 });
sliding.record(42);
sliding.reset();
console.log(sliding.snapshot().count);
```

### EventLoopDelayMonitorOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> EventLoopDelayMonitorOptions {
  resolution?: <span class="vael-tok-kw">number</span>;
}</code></pre>

Options accepted by `monitorEventLoopDelay()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>resolution</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Sampling resolution in milliseconds (default <code>10</code>).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

### IntervalHistogram

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> IntervalHistogram {
  <span class="vael-tok-kw">readonly</span> min: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> max: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> mean: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> stddev: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> count: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> exceeds: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> percentiles: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map" target="_blank" rel="noopener">Map</a>&lt;<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>&gt;;
  enable(): <span class="vael-tok-kw">boolean</span>;
  disable(): <span class="vael-tok-kw">boolean</span>;
  reset(): <span class="vael-tok-kw">void</span>;
  percentile(percentile: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;
}</code></pre>

Histogram recording event-loop scheduling delay samples in nanoseconds.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>min</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Minimum observed delay in nanoseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>max</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Maximum observed delay in nanoseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>mean</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Arithmetic mean delay in nanoseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>stddev</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Standard deviation of delay samples in nanoseconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>count</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Total number of recorded samples.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>exceeds</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Number of times the event-loop delay exceeded the histogram maximum.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>percentiles</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map" target="_blank" rel="noopener">Map</a>&lt;<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>&gt;</code></td><td>Map of recorded percentile buckets to nanosecond values.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### IntervalHistogram.enable

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>enable(): <span class="vael-tok-kw">boolean</span>;</code></pre>

Start collecting event-loop delay samples.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { monitorEventLoopDelay } from "node:perf_hooks";

const histogram = monitorEventLoopDelay({ resolution: 20 });
console.log(histogram.enable());
histogram.disable();
```

#### IntervalHistogram.disable

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>disable(): <span class="vael-tok-kw">boolean</span>;</code></pre>

Stop collecting event-loop delay samples.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { monitorEventLoopDelay } from "node:perf_hooks";

const histogram = monitorEventLoopDelay();
histogram.enable();
console.log(histogram.disable());
```

#### IntervalHistogram.reset

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>reset(): <span class="vael-tok-kw">void</span>;</code></pre>

Reset all collected histogram statistics.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { monitorEventLoopDelay } from "node:perf_hooks";

const histogram = monitorEventLoopDelay();
histogram.enable();
histogram.reset();
histogram.disable();
```

#### IntervalHistogram.percentile

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>percentile(percentile: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;</code></pre>

Return the delay value at the given `percentile` (`0 < percentile <= 100`).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>percentile</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { monitorEventLoopDelay } from "node:perf_hooks";

const histogram = monitorEventLoopDelay();
histogram.enable();
console.log(histogram.percentile(99));
histogram.disable();
```

## Type Aliases

### PerformanceObserverCallback

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">type</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">type</span> PerformanceObserverCallback = (
  list: <a class="vael-type-link" href="#performanceobserverentrylist">PerformanceObserverEntryList</a>,
  observer: <a class="vael-type-link" href="#performanceobserver">PerformanceObserver</a>,
) =&gt; <span class="vael-tok-kw">void</span>;</code></pre>

Callback invoked by a `PerformanceObserver` when new entries are recorded.

## Constants

### constants

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> constants: <a class="vael-type-link" href="#performanceconstants">PerformanceConstants</a>;</code></pre>

Performance GC and entry-type constants.

### performance

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> performance: <a class="vael-type-link" href="#performance">Performance</a>;</code></pre>

High-resolution performance measurement API.

## Default Export

### default export

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">default</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">const</span> _default: {
  <span class="vael-tok-cmt">/** `PerformanceEntry` constructor. @since 0.0.0-alpha.2 */</span>
  PerformanceEntry: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#performanceentry">PerformanceEntry</a>;
  <span class="vael-tok-cmt">/** `PerformanceMark` constructor. @since 0.0.0-alpha.2 */</span>
  PerformanceMark: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#performancemark">PerformanceMark</a>;
  <span class="vael-tok-cmt">/** `PerformanceMeasure` constructor. @since 0.0.0-alpha.2 */</span>
  PerformanceMeasure: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#performancemeasure">PerformanceMeasure</a>;
  <span class="vael-tok-cmt">/** `PerformanceObserver` constructor. @since 0.0.0-alpha.2 */</span>
  PerformanceObserver: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#performanceobserver">PerformanceObserver</a>;
  <span class="vael-tok-cmt">/** Performance constants. @since 0.0.0-alpha.2 */</span>
  <span class="vael-tok-kw">readonly</span> constants: <a class="vael-type-link" href="#performanceconstants">PerformanceConstants</a>;
  <span class="vael-tok-cmt">/** High-resolution performance timeline API. @since 0.0.0-alpha.2 */</span>
  <span class="vael-tok-kw">readonly</span> performance: <a class="vael-type-link" href="#performance">Performance</a>;
  <span class="vael-tok-cmt">/** Event-loop delay histogram monitor factory. @since 0.0.0-alpha.2 */</span>
  monitorEventLoopDelay: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#monitoreventloopdelay">monitorEventLoopDelay</a>;
  <span class="vael-tok-cmt">/** `Performance` constructor (illegal to call directly). @since 0.0.0-alpha.2 */</span>
  Performance: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#performance">Performance</a>;
  <span class="vael-tok-cmt">/** `PerformanceObserverEntryList` constructor (illegal to call directly). @since 0.0.0-alpha.2 */</span>
  PerformanceObserverEntryList: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#performanceobserverentrylist">PerformanceObserverEntryList</a>;
  <span class="vael-tok-cmt">/** `PerformanceResourceTiming` constructor (illegal to call directly). @since 0.0.0-alpha.2 */</span>
  PerformanceResourceTiming: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#performanceresourcetiming">PerformanceResourceTiming</a>;
  <span class="vael-tok-cmt">/** Histogram factory. @since 0.0.0-alpha.2 */</span>
  createHistogram: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#createhistogram">createHistogram</a>;
  <span class="vael-tok-cmt">/** Sliding-chunk histogram factory. @since 0.0.0-alpha.2 */</span>
  createSlidingWindowHistogram: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#createslidingwindowhistogram">createSlidingWindowHistogram</a>;
  <span class="vael-tok-cmt">/** Event-loop utilization counters. @since 0.0.0-alpha.2 */</span>
  eventLoopUtilization: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#eventlooputilization">eventLoopUtilization</a>;
  <span class="vael-tok-cmt">/** Import an exported histogram. @since 0.0.0-alpha.2 */</span>
  importHistogram: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#importhistogram">importHistogram</a>;
  <span class="vael-tok-cmt">/** Function timer wrapper. @since 0.0.0-alpha.2 */</span>
  timerify: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#timerify">timerify</a>;
};
<span class="vael-tok-kw">export</span> <span class="vael-tok-kw">default</span> _default;</code></pre>

Default export object providing the `node:perf_hooks` API.

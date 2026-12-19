---
title: "node:process"
description: "Node-compatible process metadata, environment variables, working directory, and exit control."
---

Node-compatible process metadata, environment variables, working directory, and exit control.

Available in both `vjs` and `vjs-lite` runtimes. Enabled by default unless
`--no-node-compat` is passed.

<div class="vael-api-header-card">
  <div class="vael-api-header-row">
    <span class="vael-api-spec"><code>import ... from "node:process"</code></span>
    <div class="vael-api-pills"><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span> <span class="vael-pill vael-pill-v8">vjs (V8)</span> <span class="vael-pill vael-pill-lite">vjs-lite (QuickJS)</span></div>
  </div>
  <div class="vael-api-feature"><strong>Cargo feature:</strong> <code>node-compat</code> (enabled by default; disable with <code>--no-node-compat</code>)</div>
  <div class="vael-api-note"><code>emitWarning</code>, <code>sourceMapsEnabled</code>, <code>setSourceMapsEnabled</code>, and <code>dlopen</code> (V8 <code>native-addons</code> + <code>--allow-native</code> only) are available on native targets. Global <code>process</code> remains opt-in via <code>--node-globals</code>.</div>
</div>

## Example

```ts
import process, { cwd, env, hrtime, platform } from "node:process";

const start = hrtime.bigint();
console.log(platform, cwd(), env.HOME ?? "");
const elapsedNs = hrtime.bigint() - start;
console.log(`Elapsed ns: ${elapsedNs}`);
process.exitCode = 0;
```

<div class="vael-api-toc">
<div class="vael-api-toc-title">API Symbols</div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Functions (41)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#cwd"><div class="vael-api-toc-name"><code>cwd</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Return the current working directory.</div></a>
<a class="vael-api-toc-item" href="#chdir"><div class="vael-api-toc-name"><code>chdir</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Change the current working directory to <code>directory</code>.</div></a>
<a class="vael-api-toc-item" href="#getbuiltinmodule"><div class="vael-api-toc-name"><code>getBuiltinModule</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.12</span></span></div><div class="vael-api-toc-desc">Return the already-built module object for a shipped <code>node:*</code> builtin.</div></a>
<a class="vael-api-toc-item" href="#exit"><div class="vael-api-toc-name"><code>exit</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Terminate the process synchronously with <code>code</code>.</div></a>
<a class="vael-api-toc-item" href="#umask"><div class="vael-api-toc-name"><code>umask</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Read (<code>umask()</code>) or set (<code>umask(mask)</code>, returning the previous mask) the process file mode creation mask. Always <code>0</code> on Windows.</div></a>
<a class="vael-api-toc-item" href="#kill"><div class="vael-api-toc-name"><code>kill</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Send <code>signal</code> (name like <code>&quot;SIGTERM&quot;</code> or a number; default <code>SIGTERM</code>) to <code>pid</code> (<code>0</code> = own process group, negative = process group).</div></a>
<a class="vael-api-toc-item" href="#memoryusage"><div class="vael-api-toc-name"><code>memoryUsage</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Return memory usage statistics.</div></a>
<a class="vael-api-toc-item" href="#cpuusage"><div class="vael-api-toc-name"><code>cpuUsage</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Return CPU time usage in microseconds, optionally relative to <code>previousValue</code>.</div></a>
<a class="vael-api-toc-item" href="#resourceusage"><div class="vael-api-toc-name"><code>resourceUsage</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Return per-process resource usage (<code>getrusage</code> on Unix; CPU/memory counters on Windows).</div></a>
<a class="vael-api-toc-item" href="#threadcpuusage"><div class="vael-api-toc-name"><code>threadCpuUsage</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Return current-thread CPU time usage in microseconds, optionally relative to a previous <code>threadCpuUsage()</code> result.</div></a>
<a class="vael-api-toc-item" href="#availablememory"><div class="vael-api-toc-name"><code>availableMemory</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Return available system memory in bytes.</div></a>
<a class="vael-api-toc-item" href="#constrainedmemory"><div class="vael-api-toc-name"><code>constrainedMemory</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Return constrained memory in bytes (physical total in VaelJS).</div></a>
<a class="vael-api-toc-item" href="#abort"><div class="vael-api-toc-name"><code>abort</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Abort the process with <code>SIGABRT</code> (never returns).</div></a>
<a class="vael-api-toc-item" href="#reallyexit"><div class="vael-api-toc-name"><code>reallyExit</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Exit immediately without emitting <code>'exit'</code>/<code>'beforeExit'</code>.</div></a>
<a class="vael-api-toc-item" href="#openstdin"><div class="vael-api-toc-name"><code>openStdin</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Return <code>process.stdin</code>.</div></a>
<a class="vael-api-toc-item" href="#loadenvfile"><div class="vael-api-toc-name"><code>loadEnvFile</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Load environment variables from a dotenv file (<code>.env</code> by default) without overwriting variables that are already set.</div></a>
<a class="vael-api-toc-item" href="#hasuncaughtexceptioncapturecallback"><div class="vael-api-toc-name"><code>hasUncaughtExceptionCaptureCallback</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Whether an uncaught-exception capture callback is registered.</div></a>
<a class="vael-api-toc-item" href="#setuncaughtexceptioncapturecallback"><div class="vael-api-toc-name"><code>setUncaughtExceptionCaptureCallback</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Set (or clear with <code>null</code>) the uncaught-exception capture callback.</div></a>
<a class="vael-api-toc-item" href="#adduncaughtexceptioncapturecallback"><div class="vael-api-toc-name"><code>addUncaughtExceptionCaptureCallback</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Add an uncaught-exception capture callback.</div></a>
<a class="vael-api-toc-item" href="#getactiveresourcesinfo"><div class="vael-api-toc-name"><code>getActiveResourcesInfo</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Names of active resources (empty in VaelJS; no handle is tracked).</div></a>
<a class="vael-api-toc-item" href="#binding"><div class="vael-api-toc-name"><code>binding</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Legacy internal binding access; always throws <code>No such module</code>.</div></a>
<a class="vael-api-toc-item" href="#execve"><div class="vael-api-toc-name"><code>execve</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Replace the current process image; unsupported in VaelJS.</div></a>
<a class="vael-api-toc-item" href="#ref"><div class="vael-api-toc-name"><code>ref</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">No-op (kept for Node parity).</div></a>
<a class="vael-api-toc-item" href="#unref"><div class="vael-api-toc-name"><code>unref</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">No-op (kept for Node parity).</div></a>
<a class="vael-api-toc-item" href="#nexttick"><div class="vael-api-toc-name"><code>nextTick</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Schedule <code>callback</code> to run on the next-tick queue after the current synchronous turn.</div></a>
<a class="vael-api-toc-item" href="#uptime"><div class="vael-api-toc-name"><code>uptime</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Return the number of seconds the current process has been running.</div></a>
<a class="vael-api-toc-item" href="#on"><div class="vael-api-toc-name"><code>on</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Register a listener for process event <code>eventName</code>.</div></a>
<a class="vael-api-toc-item" href="#once"><div class="vael-api-toc-name"><code>once</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Register a one-time listener for process event <code>eventName</code>.</div></a>
<a class="vael-api-toc-item" href="#off"><div class="vael-api-toc-name"><code>off</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Remove <code>listener</code> from process event <code>eventName</code>.</div></a>
<a class="vael-api-toc-item" href="#emit"><div class="vael-api-toc-name"><code>emit</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Synchronously emit process event <code>eventName</code> with <code>args</code>.</div></a>
<a class="vael-api-toc-item" href="#addlistener"><div class="vael-api-toc-name"><code>addListener</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Alias for <code>on(eventName, listener)</code>.</div></a>
<a class="vael-api-toc-item" href="#removelistener"><div class="vael-api-toc-name"><code>removeListener</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Alias for <code>off(eventName, listener)</code>.</div></a>
<a class="vael-api-toc-item" href="#removealllisteners"><div class="vael-api-toc-name"><code>removeAllListeners</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Remove all listeners, or all listeners for <code>eventName</code>, from <code>process</code>.</div></a>
<a class="vael-api-toc-item" href="#listeners"><div class="vael-api-toc-name"><code>listeners</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Return a copy of the array of listeners for <code>eventName</code> on <code>process</code>.</div></a>
<a class="vael-api-toc-item" href="#listenercount"><div class="vael-api-toc-name"><code>listenerCount</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Return the number of listeners registered for <code>eventName</code> on <code>process</code>.</div></a>
<a class="vael-api-toc-item" href="#prependlistener"><div class="vael-api-toc-name"><code>prependListener</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Prepend a listener for process event <code>eventName</code>.</div></a>
<a class="vael-api-toc-item" href="#prependoncelistener"><div class="vael-api-toc-name"><code>prependOnceListener</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Prepend a one-time listener for process event <code>eventName</code>.</div></a>
<a class="vael-api-toc-item" href="#rawlisteners"><div class="vael-api-toc-name"><code>rawListeners</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Return the raw listener list for <code>eventName</code> (including <code>once</code> wrappers).</div></a>
<a class="vael-api-toc-item" href="#setsourcemapsenabled"><div class="vael-api-toc-name"><code>setSourceMapsEnabled</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></span></div><div class="vael-api-toc-desc">Set the compatibility boolean flag returned by <code>process.sourceMapsEnabled</code>.</div></a>
<a class="vael-api-toc-item" href="#emitwarning"><div class="vael-api-toc-name"><code>emitWarning</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></span></div><div class="vael-api-toc-desc">Emit a custom or deprecation warning asynchronously via <code>'warning'</code> listeners on <code>process</code> and write formatted warning output to <code>stderr</code>.</div></a>
<a class="vael-api-toc-item" href="#dlopen"><div class="vael-api-toc-name"><code>dlopen</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.17</span></span></div><div class="vael-api-toc-desc">Load a trusted native <code>.node</code> addon into <code>module.exports</code>.</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Interfaces (12)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#hrtime"><div class="vael-api-toc-name"><code>HrTime</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">High-resolution real-time clock helper (<code>process.hrtime</code>).</div></a>
<a class="vael-api-toc-item" href="#memoryusage-1"><div class="vael-api-toc-name"><code>MemoryUsage</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Memory usage snapshot returned by memoryUsage.</div></a>
<a class="vael-api-toc-item" href="#cpuusage-1"><div class="vael-api-toc-name"><code>CpuUsage</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">CPU time usage in microseconds, as returned by cpuUsage and threadCpuUsage.</div></a>
<a class="vael-api-toc-item" href="#resourceusage-1"><div class="vael-api-toc-name"><code>ResourceUsage</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Resource usage returned by resourceUsage.</div></a>
<a class="vael-api-toc-item" href="#processrelease"><div class="vael-api-toc-name"><code>ProcessRelease</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Release info returned by release.</div></a>
<a class="vael-api-toc-item" href="#processconfig"><div class="vael-api-toc-name"><code>ProcessConfig</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Build configuration returned by config.</div></a>
<a class="vael-api-toc-item" href="#processversions"><div class="vael-api-toc-name"><code>ProcessVersions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Runtime component version map.</div></a>
<a class="vael-api-toc-item" href="#processfeatures"><div class="vael-api-toc-name"><code>ProcessFeatures</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></span></div><div class="vael-api-toc-desc">Runtime capability flags mirroring Node's <code>process.features</code>.</div></a>
<a class="vael-api-toc-item" href="#processreadablestream"><div class="vael-api-toc-name"><code>ProcessReadableStream</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Standard input stream interface exposed as <code>process.stdin</code>.</div></a>
<a class="vael-api-toc-item" href="#processwritablestream"><div class="vael-api-toc-name"><code>ProcessWritableStream</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Standard output/error stream interface exposed as <code>process.stdout</code> and <code>process.stderr</code>.</div></a>
<a class="vael-api-toc-item" href="#processobject"><div class="vael-api-toc-name"><code>ProcessObject</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Full <code>process</code> object type exported as the default export of <code>&quot;node:process&quot;</code>.</div></a>
<a class="vael-api-toc-item" href="#processwarningoptions"><div class="vael-api-toc-name"><code>ProcessWarningOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></span></div><div class="vael-api-toc-desc">Options accepted by emitWarning.</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Constants (38)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#argv"><div class="vael-api-toc-name"><code>argv</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">In CLI scripts: <code>[execPath, absolute script path | URL | &quot;[eval]&quot;, ...args]</code>. Runtime flags and CLI separators consumed by the runtime ar...</div></a>
<a class="vael-api-toc-item" href="#env"><div class="vael-api-toc-name"><code>env</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Live environment variable map.</div></a>
<a class="vael-api-toc-item" href="#exitcode"><div class="vael-api-toc-name"><code>exitCode</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Exit code to use when the process exits normally. <code>undefined</code>/<code>null</code> clears it; numbers and numeric strings must be safe integers.</div></a>
<a class="vael-api-toc-item" href="#platform"><div class="vael-api-toc-name"><code>platform</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Operating system platform identifier (such as <code>&quot;linux&quot;</code>, <code>&quot;darwin&quot;</code>, or <code>&quot;win32&quot;</code>).</div></a>
<a class="vael-api-toc-item" href="#arch"><div class="vael-api-toc-name"><code>arch</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">CPU architecture identifier (such as <code>&quot;x64&quot;</code> or <code>&quot;arm64&quot;</code>).</div></a>
<a class="vael-api-toc-item" href="#pid"><div class="vael-api-toc-name"><code>pid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Current process ID.</div></a>
<a class="vael-api-toc-item" href="#getuid"><div class="vael-api-toc-name"><code>getuid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></span></div><div class="vael-api-toc-desc">Return the numeric real user ID of the current process on Unix.</div></a>
<a class="vael-api-toc-item" href="#geteuid"><div class="vael-api-toc-name"><code>geteuid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></span></div><div class="vael-api-toc-desc">Return the numeric effective user ID of the current process on Unix.</div></a>
<a class="vael-api-toc-item" href="#getgid"><div class="vael-api-toc-name"><code>getgid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></span></div><div class="vael-api-toc-desc">Return the numeric real group ID of the current process on Unix.</div></a>
<a class="vael-api-toc-item" href="#getegid"><div class="vael-api-toc-name"><code>getegid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></span></div><div class="vael-api-toc-desc">Return the numeric effective group ID of the current process on Unix.</div></a>
<a class="vael-api-toc-item" href="#getgroups"><div class="vael-api-toc-name"><code>getgroups</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></span></div><div class="vael-api-toc-desc">Return the supplementary group IDs of the current process on Unix.</div></a>
<a class="vael-api-toc-item" href="#ppid"><div class="vael-api-toc-name"><code>ppid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Parent process ID (<code>0</code> when unavailable).</div></a>
<a class="vael-api-toc-item" href="#release"><div class="vael-api-toc-name"><code>release</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Node release information (VaelJS reports the <code>node</code> compatibility surface with empty LTS/URL fields).</div></a>
<a class="vael-api-toc-item" href="#config"><div class="vael-api-toc-name"><code>config</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Build-time configuration variables (supported subset).</div></a>
<a class="vael-api-toc-item" href="#allowednodeenvironmentflags"><div class="vael-api-toc-name"><code>allowedNodeEnvironmentFlags</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Flags allowed in <code>NODE_OPTIONS</code>-style environment variables.</div></a>
<a class="vael-api-toc-item" href="#title"><div class="vael-api-toc-name"><code>title</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Process title (settable; stored in-process only).</div></a>
<a class="vael-api-toc-item" href="#debugport"><div class="vael-api-toc-name"><code>debugPort</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Inspector port (no inspector is attached in VaelJS).</div></a>
<a class="vael-api-toc-item" href="#moduleloadlist"><div class="vael-api-toc-name"><code>moduleLoadList</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Internal module load list (empty in VaelJS).</div></a>
<a class="vael-api-toc-item" href="#channel"><div class="vael-api-toc-name"><code>channel</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">IPC channel; <code>undefined</code> when not spawned with IPC.</div></a>
<a class="vael-api-toc-item" href="#permission"><div class="vael-api-toc-name"><code>permission</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Permission model handle; <code>undefined</code> (model not enabled) in VaelJS.</div></a>
<a class="vael-api-toc-item" href="#report"><div class="vael-api-toc-name"><code>report</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Diagnostic report helpers (minimal snapshot).</div></a>
<a class="vael-api-toc-item" href="#setuid"><div class="vael-api-toc-name"><code>setuid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Set the real user ID (number or username) on Unix; <code>undefined</code> on Windows.</div></a>
<a class="vael-api-toc-item" href="#seteuid"><div class="vael-api-toc-name"><code>seteuid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Set the effective user ID on Unix; <code>undefined</code> on Windows.</div></a>
<a class="vael-api-toc-item" href="#setgid"><div class="vael-api-toc-name"><code>setgid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Set the real group ID (number or group name) on Unix; <code>undefined</code> on Windows.</div></a>
<a class="vael-api-toc-item" href="#setegid"><div class="vael-api-toc-name"><code>setegid</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Set the effective group ID on Unix; <code>undefined</code> on Windows.</div></a>
<a class="vael-api-toc-item" href="#setgroups"><div class="vael-api-toc-name"><code>setgroups</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Set supplementary group IDs on Unix; <code>undefined</code> on Windows.</div></a>
<a class="vael-api-toc-item" href="#initgroups"><div class="vael-api-toc-name"><code>initgroups</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></span></div><div class="vael-api-toc-desc">Initialize supplementary groups for a user on Unix; <code>undefined</code> on Windows.</div></a>
<a class="vael-api-toc-item" href="#version"><div class="vael-api-toc-name"><code>version</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Runtime Node-compatibility version string (for example <code>&quot;v22.0.0&quot;</code>).</div></a>
<a class="vael-api-toc-item" href="#versions"><div class="vael-api-toc-name"><code>versions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Runtime component version map (includes <code>node</code>, <code>vjs</code> and <code>vaeljs</code> on both engines, plus <code>v8</code> on V8 or <code>quickjs</code> on Lite).</div></a>
<a class="vael-api-toc-item" href="#features"><div class="vael-api-toc-name"><code>features</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></span></div><div class="vael-api-toc-desc">Frozen runtime capability flags (<code>process.features</code>).</div></a>
<a class="vael-api-toc-item" href="#hrtime-1"><div class="vael-api-toc-name"><code>hrtime</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">High-resolution timer function with <code>.bigint()</code>.</div></a>
<a class="vael-api-toc-item" href="#stdin"><div class="vael-api-toc-name"><code>stdin</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Standard input stream (<code>fd 0</code>).</div></a>
<a class="vael-api-toc-item" href="#stdout"><div class="vael-api-toc-name"><code>stdout</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Standard output stream (<code>fd 1</code>).</div></a>
<a class="vael-api-toc-item" href="#stderr"><div class="vael-api-toc-name"><code>stderr</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Standard error stream (<code>fd 2</code>).</div></a>
<a class="vael-api-toc-item" href="#argv0"><div class="vael-api-toc-name"><code>argv0</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Original value of <code>argv[0]</code> passed when the runtime started.</div></a>
<a class="vael-api-toc-item" href="#execpath"><div class="vael-api-toc-name"><code>execPath</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Absolute pathname of the executable that started the runtime.</div></a>
<a class="vael-api-toc-item" href="#execargv"><div class="vael-api-toc-name"><code>execArgv</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></span></div><div class="vael-api-toc-desc">Runtime-specific command-line options passed before the script path.</div></a>
<a class="vael-api-toc-item" href="#sourcemapsenabled"><div class="vael-api-toc-name"><code>sourceMapsEnabled</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></span></div><div class="vael-api-toc-desc">Compatibility boolean flag set by setSourceMapsEnabled.</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Default Export (1)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#default-export-1"><div class="vael-api-toc-name"><code>default export</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></span></div><div class="vael-api-toc-desc">Default export object providing the <code>node:process</code> API.</div></a>
</div></div>
</div>

## Functions

### cwd

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> cwd(): <span class="vael-tok-kw">string</span>;</code></pre>

Return the current working directory.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code> — Current working directory path string.</div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>Error</code> — with <code>code = &quot;EIO&quot;</code> or <code>&quot;EINVAL&quot;</code> if the working directory cannot be queried or is not valid UTF-8.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { cwd } from "node:process";

console.log(cwd());
```

### chdir

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> chdir(directory: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Change the current working directory to `directory`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>directory</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Target directory path.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>TypeError</code> — when <code>directory</code> is not a string.</li><li><code>Error</code> — with <code>code</code> <code>&quot;ENOENT&quot;</code>, <code>&quot;ENOTDIR&quot;</code>, <code>&quot;EACCES&quot;</code>, <code>&quot;EINVAL&quot;</code>, or <code>&quot;EIO&quot;</code>.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { chdir, cwd } from "node:process";

const prev = cwd();
chdir("/tmp");
chdir(prev);
```

### getBuiltinModule

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.12</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> getBuiltinModule(specifier: <span class="vael-tok-kw">string</span>): object | <span class="vael-tok-kw">undefined</span>;</code></pre>

Return the already-built module object for a shipped `node:*` builtin.

`specifier` is normalized with a `node:` prefix when missing. Non-string
arguments, prototype keys (`"toString"`, `"__proto__"`, `"constructor"`),
and unshipped names (`"inspector"`, `"node:inspector"`) return `undefined` and never throw.
`node:async_hooks` is shipped on both engines (a pure-JS fallback on
`vjs-lite`).
`wasm32` does not install `node:process`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>specifier</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Builtin name, with or without a <code>node:</code> prefix.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">object | <span class="vael-tok-kw">undefined</span></code> — The shipped module object, or <code>undefined</code> when it is not in the active engine's map.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { getBuiltinModule } from "node:process";

const fs = getBuiltinModule("fs");
const missing = getBuiltinModule("inspector");
console.log(typeof fs, missing);
```

### exit

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> exit(code?: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">never</span>;</code></pre>

Terminate the process synchronously with `code`.

Uses `process.exitCode` (default `0`) when `code` is `undefined` or
`null`. Emits `'exit'` (never `'beforeExit'`), then terminates
immediately: pending timers and handles do not run afterwards.
Never returns on success.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>code</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Optional integer exit status code.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">never</span></code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>TypeError</code> — with <code>code = &quot;ERR_INVALID_ARG_TYPE&quot;</code> for non-numeric/non-string values.</li><li><code>RangeError</code> — with <code>code = &quot;ERR_OUT_OF_RANGE&quot;</code> for non-integer or unsafe values.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { exit } from "node:process";

exit(0);
```

### umask

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> umask(mask?: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">number</span>;</code></pre>

Read (`umask()`) or set (`umask(mask)`, returning the previous mask)
the process file mode creation mask. Always `0` on Windows.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>mask</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { umask } from "node:process";

umask(0o022);
```

### kill

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> kill(pid: <span class="vael-tok-kw">number</span>, signal?: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">boolean</span>;</code></pre>

Send `signal` (name like `"SIGTERM"` or a number; default `SIGTERM`)
to `pid` (`0` = own process group, negative = process group).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>pid</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>signal</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code> — <code>true</code> on success.</div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>TypeError</code> — with <code>code = &quot;ERR_INVALID_ARG_TYPE&quot;</code> for non-numeric <code>pid</code>.<br><br>with <code>code = &quot;ERR_UNKNOWN_SIGNAL&quot;</code> for unknown signal names.</li><li><code>RangeError</code> — with <code>code = &quot;ERR_OUT_OF_RANGE&quot;</code> for out-of-range <code>pid</code>.</li><li><code>Error</code> — with <code>code = &quot;ESRCH&quot;</code>/<code>&quot;EPERM&quot;</code>/<code>&quot;EINVAL&quot;</code> for OS failures.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { kill } from "node:process";

kill(process.pid, 0);
```

### memoryUsage

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> memoryUsage(): <a class="vael-type-link" href="#memoryusage-1">MemoryUsage</a>;</code></pre>

Return memory usage statistics.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#memoryusage-1">MemoryUsage</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { memoryUsage } from "node:process";

console.log(memoryUsage().rss);
```

### cpuUsage

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> cpuUsage(previousValue?: <a class="vael-type-link" href="#cpuusage-1">CpuUsage</a>): <a class="vael-type-link" href="#cpuusage-1">CpuUsage</a>;</code></pre>

Return CPU time usage in microseconds, optionally relative to `previousValue`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>previousValue</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#cpuusage-1">CpuUsage</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#cpuusage-1">CpuUsage</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { cpuUsage } from "node:process";

console.log(cpuUsage().user);
```

### resourceUsage

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> resourceUsage(): <a class="vael-type-link" href="#resourceusage-1">ResourceUsage</a>;</code></pre>

Return per-process resource usage (`getrusage` on Unix; CPU/memory
counters on Windows).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#resourceusage-1">ResourceUsage</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { resourceUsage } from "node:process";

console.log(resourceUsage().maxRSS);
```

### threadCpuUsage

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> threadCpuUsage(previousValue?: <a class="vael-type-link" href="#cpuusage-1">CpuUsage</a>): <a class="vael-type-link" href="#cpuusage-1">CpuUsage</a>;</code></pre>

Return current-thread CPU time usage in microseconds, optionally
relative to a previous `threadCpuUsage()` result.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>previousValue</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#cpuusage-1">CpuUsage</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#cpuusage-1">CpuUsage</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { threadCpuUsage } from "node:process";

console.log(threadCpuUsage().user);
```

### availableMemory

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> availableMemory(): <span class="vael-tok-kw">number</span>;</code></pre>

Return available system memory in bytes.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { availableMemory } from "node:process";

console.log(availableMemory());
```

### constrainedMemory

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> constrainedMemory(): <span class="vael-tok-kw">number</span>;</code></pre>

Return constrained memory in bytes (physical total in VaelJS).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { constrainedMemory } from "node:process";

console.log(constrainedMemory());
```

### abort

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> abort(): <span class="vael-tok-kw">never</span>;</code></pre>

Abort the process with `SIGABRT` (never returns).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">never</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { abort } from "node:process";

abort();
```

### reallyExit

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> reallyExit(code?: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">never</span>;</code></pre>

Exit immediately without emitting `'exit'`/`'beforeExit'`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>code</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">never</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { reallyExit } from "node:process";

reallyExit(1);
```

### openStdin

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> openStdin(): <a class="vael-type-link" href="#processreadablestream">ProcessReadableStream</a>;</code></pre>

Return `process.stdin`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#processreadablestream">ProcessReadableStream</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { openStdin } from "node:process";

const stdin = openStdin();
```

### loadEnvFile

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> loadEnvFile(path?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Load environment variables from a dotenv file (`.env` by default)
without overwriting variables that are already set.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>path</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { loadEnvFile } from "node:process";

loadEnvFile(".env");
```

### hasUncaughtExceptionCaptureCallback

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> hasUncaughtExceptionCaptureCallback(): <span class="vael-tok-kw">boolean</span>;</code></pre>

Whether an uncaught-exception capture callback is registered.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { hasUncaughtExceptionCaptureCallback } from "node:process";

console.log(hasUncaughtExceptionCaptureCallback());
```

### setUncaughtExceptionCaptureCallback

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> setUncaughtExceptionCaptureCallback(fn: ((err: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a>) =&gt; <span class="vael-tok-kw">void</span>) | <span class="vael-tok-kw">null</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Set (or clear with `null`) the uncaught-exception capture callback.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>fn</code></td><td><code class="vael-type-inline">((err: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a>) =&gt; <span class="vael-tok-kw">void</span>) | <span class="vael-tok-kw">null</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { setUncaughtExceptionCaptureCallback } from "node:process";

setUncaughtExceptionCaptureCallback((err) => console.error(err));
```

### addUncaughtExceptionCaptureCallback

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> addUncaughtExceptionCaptureCallback(fn: (err: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a>) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Add an uncaught-exception capture callback.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>fn</code></td><td><code class="vael-type-inline">(err: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a>) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { addUncaughtExceptionCaptureCallback } from "node:process";

addUncaughtExceptionCaptureCallback((err) => console.error(err));
```

### getActiveResourcesInfo

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> getActiveResourcesInfo(): <span class="vael-tok-kw">string</span>[];</code></pre>

Names of active resources (empty in VaelJS; no handle is tracked).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">string</span>[]</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { getActiveResourcesInfo } from "node:process";

console.log(getActiveResourcesInfo());
```

### binding

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> binding(name?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">never</span>;</code></pre>

Legacy internal binding access; always throws `No such module`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">never</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { binding } from "node:process";

binding("http_parser");
```

### execve

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> execve(file: <span class="vael-tok-kw">string</span>, args?: <span class="vael-tok-kw">string</span>[], env?: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span>&gt;): <span class="vael-tok-kw">never</span>;</code></pre>

Replace the current process image; unsupported in VaelJS.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>file</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>args</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span>[]</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>env</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span>&gt;</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">never</span></code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>Error</code> — with <code>code = &quot;ERR_UNSUPPORTED&quot;</code>.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { execve } from "node:process";

execve("/bin/true", [], {});
```

### ref

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> ref(): <span class="vael-tok-kw">void</span>;</code></pre>

No-op (kept for Node parity).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { ref } from "node:process";

ref();
```

### unref

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> unref(): <span class="vael-tok-kw">void</span>;</code></pre>

No-op (kept for Node parity).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { unref } from "node:process";

unref();
```

### nextTick

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> nextTick&lt;TArgs <span class="vael-tok-kw">extends</span> <span class="vael-tok-kw">any</span>[]&gt;(
  callback: (...args: TArgs) =&gt; <span class="vael-tok-kw">void</span>,
  ...args: TArgs
): <span class="vael-tok-kw">void</span>;</code></pre>

Schedule `callback` to run on the next-tick queue after the current synchronous turn.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>callback</code></td><td><code class="vael-type-inline">(...args: TArgs) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Function invoked on the next tick.</td></tr><tr><td><code>...args</code></td><td><code class="vael-type-inline">TArgs</code></td><td>Additional arguments forwarded to <code>callback</code>.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>TypeError</code> — when <code>callback</code> is not a function.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { nextTick } from "node:process";

nextTick((label: string) => {
  console.log(label);
}, "deferred");
```

### uptime

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> uptime(): <span class="vael-tok-kw">number</span>;</code></pre>

Return the number of seconds the current process has been running.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code> — Process uptime in seconds.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { uptime } from "node:process";

console.log(uptime().toFixed(3));
```

### on

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> on(
  eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>,
  listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>,
): <a class="vael-type-link" href="#processobject">ProcessObject</a>;</code></pre>

Register a listener for process event `eventName`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td>Event name or symbol.</td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Callback invoked when <code>eventName</code> is emitted.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#processobject">ProcessObject</a></code> — The <code>process</code> object for chaining.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { on } from "node:process";

on("beforeExit", (code) => {
  console.log("exiting with", code);
});
```

### once

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> once(
  eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>,
  listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>,
): <a class="vael-type-link" href="#processobject">ProcessObject</a>;</code></pre>

Register a one-time listener for process event `eventName`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td>Event name or symbol.</td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Callback invoked at most once.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#processobject">ProcessObject</a></code> — The <code>process</code> object for chaining.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { once } from "node:process";

once("exit", (code) => {
  console.log("exited", code);
});
```

### off

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> off(
  eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>,
  listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>,
): <a class="vael-type-link" href="#processobject">ProcessObject</a>;</code></pre>

Remove `listener` from process event `eventName`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td>Event name or symbol.</td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Listener function to remove.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#processobject">ProcessObject</a></code> — The <code>process</code> object for chaining.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { on, off } from "node:process";

const handler = () => {};
on("custom", handler);
off("custom", handler);
```

### emit

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> emit(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, ...args: <span class="vael-tok-kw">any</span>[]): <span class="vael-tok-kw">boolean</span>;</code></pre>

Synchronously emit process event `eventName` with `args`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td>Event name or symbol.</td></tr><tr><td><code>...args</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">any</span>[]</code></td><td>Arguments passed to listeners.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code> — <code>true</code> if any listeners ran, otherwise <code>false</code>.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { on, emit } from "node:process";

on("app:ready", (port) => console.log("listening on", port));
emit("app:ready", 3000);
```

### addListener

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> addListener(
  eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>,
  listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>,
): <a class="vael-type-link" href="#processobject">ProcessObject</a>;</code></pre>

Alias for `on(eventName, listener)`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td>Event name or symbol.</td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Callback invoked when <code>eventName</code> is emitted.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#processobject">ProcessObject</a></code> — The <code>process</code> object for chaining.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { addListener } from "node:process";

addListener("unhandledRejection", (reason) => {
  console.error(reason);
});
```

### removeListener

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> removeListener(
  eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>,
  listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>,
): <a class="vael-type-link" href="#processobject">ProcessObject</a>;</code></pre>

Alias for `off(eventName, listener)`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td>Event name or symbol.</td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Listener function to remove.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#processobject">ProcessObject</a></code> — The <code>process</code> object for chaining.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { addListener, removeListener } from "node:process";

const fn = () => {};
addListener("custom", fn);
removeListener("custom", fn);
```

### removeAllListeners

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> removeAllListeners(eventName?: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>): <a class="vael-type-link" href="#processobject">ProcessObject</a>;</code></pre>

Remove all listeners, or all listeners for `eventName`, from `process`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td>Optional event name or symbol.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#processobject">ProcessObject</a></code> — The <code>process</code> object for chaining.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { on, removeAllListeners } from "node:process";

on("custom", () => {});
removeAllListeners("custom");
```

### listeners

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> listeners(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array" target="_blank" rel="noopener">Array</a>&lt;(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>&gt;;</code></pre>

Return a copy of the array of listeners for `eventName` on `process`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td>Event name or symbol.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array" target="_blank" rel="noopener">Array</a>&lt;(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>&gt;</code> — Array of registered listener functions.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { on, listeners } from "node:process";

on("custom", () => {});
console.log(listeners("custom").length);
```

### listenerCount

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> listenerCount(
  eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>,
  listener?: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>,
): <span class="vael-tok-kw">number</span>;</code></pre>

Return the number of listeners registered for `eventName` on `process`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td>Event name or symbol.</td></tr><tr><td><code>listener</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Optional specific listener to count.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code> — Number of matching listeners.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { on, listenerCount } from "node:process";

on("custom", () => {});
console.log(listenerCount("custom")); // 1
```

### prependListener

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> prependListener(
  eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>,
  listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>,
): <a class="vael-type-link" href="#processobject">ProcessObject</a>;</code></pre>

Prepend a listener for process event `eventName`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#processobject">ProcessObject</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { prependListener } from "node:process";

prependListener("exit", () => {});
```

### prependOnceListener

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> prependOnceListener(
  eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>,
  listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>,
): <a class="vael-type-link" href="#processobject">ProcessObject</a>;</code></pre>

Prepend a one-time listener for process event `eventName`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#processobject">ProcessObject</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { prependOnceListener } from "node:process";

prependOnceListener("exit", () => {});
```

### rawListeners

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> rawListeners(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array" target="_blank" rel="noopener">Array</a>&lt;(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>&gt;;</code></pre>

Return the raw listener list for `eventName` (including `once` wrappers).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array" target="_blank" rel="noopener">Array</a>&lt;(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { rawListeners } from "node:process";

console.log(rawListeners("exit").length);
```

### setSourceMapsEnabled

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.14</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> setSourceMapsEnabled(enabled: <span class="vael-tok-kw">boolean</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Set the compatibility boolean flag returned by `process.sourceMapsEnabled`.

Updates the boolean state only; no runtime source-map stack trace rewriting
is performed.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>enabled</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Boolean flag controlling <code>process.sourceMapsEnabled</code>.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>TypeError</code> — <code>ERR_INVALID_ARG_TYPE</code> when <code>enabled</code> is not a boolean.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import process from "node:process";

process.setSourceMapsEnabled(true);
console.log(process.sourceMapsEnabled);
```

### emitWarning

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.14</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> emitWarning(
  warning: <span class="vael-tok-kw">string</span> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a>,
  typeOrOptions?: <span class="vael-tok-kw">string</span> | <a class="vael-type-link" href="#processwarningoptions">ProcessWarningOptions</a>,
  code?: <span class="vael-tok-kw">string</span> | ((...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>),
  ctor?: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>,
): <span class="vael-tok-kw">void</span>;</code></pre>

Emit a custom or deprecation warning asynchronously via `'warning'` listeners
on `process` and write formatted warning output to `stderr`.

Deprecation warnings (`name === "DeprecationWarning"`) are suppressed when
`process.noDeprecation` is truthy. Otherwise, installing `'warning'`
listeners does not suppress the default `stderr` output.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>warning</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a></code></td><td>Warning message or <code>Error</code> instance.</td></tr><tr><td><code>typeOrOptions</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <a class="vael-type-link" href="#processwarningoptions">ProcessWarningOptions</a></code></td><td>Warning type string or options object.</td></tr><tr><td><code>code</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | ((...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>)</code></td><td>Optional warning code or stack-cutoff constructor when <code>typeOrOptions</code> is a string.</td></tr><tr><td><code>ctor</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span></code></td><td>Optional function frame omitted from the captured warning stack trace.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>TypeError</code> — <code>ERR_INVALID_ARG_TYPE</code> when <code>warning</code> or option fields have invalid types.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import process from "node:process";

process.emitWarning("Legacy API used", { type: "DeprecationWarning", code: "DEP0001" });
```

### dlopen

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.17</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> dlopen(
  module: { exports: <span class="vael-tok-kw">unknown</span> },
  filename: <span class="vael-tok-kw">string</span>,
  flags?: <span class="vael-tok-kw">number</span>,
): <span class="vael-tok-kw">void</span>;</code></pre>

Load a trusted native `.node` addon into `module.exports`.

Only available on V8 builds compiled with the opt-in `native-addons`
Cargo feature and run with `--allow-native`; a build without the feature
throws `ERR_NATIVE_NOT_BUILT`, and `vjs-lite` throws
`ERR_NATIVE_UNSUPPORTED_ENGINE`. Native addons run with full process
authority and must never be loaded from untrusted code.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>module</code></td><td><code class="vael-type-inline">{ exports: <span class="vael-tok-kw">unknown</span> }</code></td><td>Module object (or a <code>new Module()</code> record) whose <code>exports</code> the addon initializes.</td></tr><tr><td><code>filename</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Local addon filename.</td></tr><tr><td><code>flags</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Accepted for Node parity and ignored: VaelJS always loads with <code>RTLD_NOW</code> semantics through its verified-image loader. A non-number flags value throws <code>ERR_INVALID_ARG_TYPE</code>.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>Error</code> — <code>ERR_NATIVE_NOT_BUILT</code> without the <code>native-addons</code> feature, <code>ERR_NATIVE_DENIED</code> without <code>--allow-native</code>, or <code>ERR_NATIVE_UNSUPPORTED_ENGINE</code> on Lite.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import process from "node:process";

const mod = { exports: {} };
process.dlopen(mod, "./addon.node");
```

## Interfaces

### HrTime

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> HrTime {
  (time?: [<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>]): [<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>];
  <span class="vael-tok-kw">bigint</span>(): <span class="vael-tok-kw">bigint</span>;
}</code></pre>

High-resolution real-time clock helper (`process.hrtime`).

<div class="vael-api-sublabel">Call Signature</div>
<pre class="vael-sig"><code>(time?: [<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>]): [<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>];</code></pre>

Return `[seconds, nanoseconds]` tuple relative to an arbitrary time or `time`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>time</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">[<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>]</code></td><td>Optional previous <code>[seconds, nanoseconds]</code> tuple to compute a diff against.</td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">[<span class="vael-tok-kw">number</span>, <span class="vael-tok-kw">number</span>]</code> — Two-element <code>[seconds, nanoseconds]</code> tuple.</div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Exceptions</div><ul class="vael-api-throws"><li><code>TypeError</code> — when <code>time</code> is supplied and is not a two-element <code>[number, number]</code> array.</li></ul></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { hrtime } from "node:process";

const start = hrtime();
const diff = hrtime(start);
console.log(diff[0], diff[1]);
```

<div class="vael-api-sublabel">Methods</div>

#### HrTime.bigint

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">bigint</span>(): <span class="vael-tok-kw">bigint</span>;</code></pre>

Return current high-resolution time in nanoseconds as a `bigint`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">bigint</span></code> — Monotonic clock reading in nanoseconds.</div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { hrtime } from "node:process";

const t0 = hrtime.bigint();
const t1 = hrtime.bigint();
console.log(t1 - t0);
```

### MemoryUsage

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> MemoryUsage {
  rss: <span class="vael-tok-kw">number</span>;
  heapTotal: <span class="vael-tok-kw">number</span>;
  heapUsed: <span class="vael-tok-kw">number</span>;
  external: <span class="vael-tok-kw">number</span>;
  arrayBuffers: <span class="vael-tok-kw">number</span>;
}</code></pre>

Memory usage snapshot returned by memoryUsage.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>rss</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Resident set size in bytes.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>heapTotal</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Heap allocated size in bytes (engine heap when available).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>heapUsed</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Heap used size in bytes.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>external</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>External (off-heap) memory in bytes; <code>0</code> in VaelJS.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>arrayBuffers</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>ArrayBuffer memory in bytes; <code>0</code> in VaelJS.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr></tbody></table></div>

### CpuUsage

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> CpuUsage {
  user: <span class="vael-tok-kw">number</span>;
  system: <span class="vael-tok-kw">number</span>;
}</code></pre>

CPU time usage in microseconds, as returned by cpuUsage and threadCpuUsage.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>user</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>system</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr></tbody></table></div>

### ResourceUsage

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ResourceUsage {
  userCPUTime: <span class="vael-tok-kw">number</span>;
  systemCPUTime: <span class="vael-tok-kw">number</span>;
  maxRSS: <span class="vael-tok-kw">number</span>;
  sharedMemorySize: <span class="vael-tok-kw">number</span>;
  unsharedDataSize: <span class="vael-tok-kw">number</span>;
  unsharedStackSize: <span class="vael-tok-kw">number</span>;
  minorPageFault: <span class="vael-tok-kw">number</span>;
  majorPageFault: <span class="vael-tok-kw">number</span>;
  swappedOut: <span class="vael-tok-kw">number</span>;
  fsRead: <span class="vael-tok-kw">number</span>;
  fsWrite: <span class="vael-tok-kw">number</span>;
  ipcSent: <span class="vael-tok-kw">number</span>;
  ipcReceived: <span class="vael-tok-kw">number</span>;
  signalsCount: <span class="vael-tok-kw">number</span>;
  voluntaryContextSwitches: <span class="vael-tok-kw">number</span>;
  involuntaryContextSwitches: <span class="vael-tok-kw">number</span>;
}</code></pre>

Resource usage returned by resourceUsage.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>userCPUTime</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>systemCPUTime</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>maxRSS</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>sharedMemorySize</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>unsharedDataSize</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>unsharedStackSize</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>minorPageFault</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>majorPageFault</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>swappedOut</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>fsRead</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>fsWrite</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>ipcSent</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>ipcReceived</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>signalsCount</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>voluntaryContextSwitches</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>involuntaryContextSwitches</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr></tbody></table></div>

### ProcessRelease

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ProcessRelease {
  name: <span class="vael-tok-kw">string</span>;
  lts: <span class="vael-tok-kw">string</span>;
  sourceUrl: <span class="vael-tok-kw">string</span>;
  headersUrl: <span class="vael-tok-kw">string</span>;
}</code></pre>

Release info returned by release.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>name</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>lts</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>sourceUrl</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>headersUrl</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr></tbody></table></div>

### ProcessConfig

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ProcessConfig {
  variables: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">boolean</span>&gt;;
}</code></pre>

Build configuration returned by config.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>variables</code> </td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">boolean</span>&gt;</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr></tbody></table></div>

### ProcessVersions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ProcessVersions {
  napi?: <span class="vael-tok-kw">string</span>;
  node: <span class="vael-tok-kw">string</span>;
  vjs: <span class="vael-tok-kw">string</span>;
  vaeljs?: <span class="vael-tok-kw">string</span>;
  v8?: <span class="vael-tok-kw">string</span>;
  quickjs?: <span class="vael-tok-kw">string</span>;
  [key: <span class="vael-tok-kw">string</span>]: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>;
}</code></pre>

Runtime component version map.

`node` and `vjs` are always present. V8 builds add `v8`; Lite builds add
`quickjs`. `napi` is present only when native addons are authorized for
this runtime (`--allow-native`); it is absent by default, on builds without
the `native-addons` feature, and inside `node:worker_threads`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>napi</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Node-API bridge version, only while native addons are authorized.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>node</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Node-compatibility version.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>vjs</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>VaelJS version (also mirrored as <code>vaeljs</code> on both engines).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>vaeljs</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>VaelJS version alias, present on both engines.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>v8</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>V8 version on the <code>vjs</code> runtime.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>quickjs</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>QuickJS version on the <code>vjs-lite</code> runtime.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr></tbody></table></div>

### ProcessFeatures

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.14</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ProcessFeatures {
  <span class="vael-tok-kw">readonly</span> inspector: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> debug: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> uv: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> ipv6: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> tls_alpn: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> tls_sni: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> tls_ocsp: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> tls: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> openssl_is_boringssl: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> cached_builtins: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> require_module: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> dtls: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> quic: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> typescript: <span class="vael-tok-str">&quot;strip&quot;</span>;
}</code></pre>

Runtime capability flags mirroring Node's `process.features`.

`require_module` is always `true` because confined synchronous
ESM-from-CJS loading is supported on both engines. The TLS flags are
`true` on `vjs` only, where the native TLS backend exists.

<div class="vael-api-sublabel">Example</div>

```ts
import process from "node:process";

if (process.features.tls) {
  console.log("TLS transport is available");
}
```

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>inspector</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether the inspector is available.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>debug</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether this is a debug build.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>uv</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether libuv is used.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>ipv6</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether IPv6 is supported.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>tls_alpn</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether TLS ALPN is supported.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>tls_sni</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether TLS SNI is supported.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>tls_ocsp</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether TLS OCSP is supported.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>tls</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether TLS is supported.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>openssl_is_boringssl</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether OpenSSL is BoringSSL.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>cached_builtins</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether built-ins are cached.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>require_module</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether synchronous ESM-from-CJS loading is supported.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>dtls</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether DTLS is supported.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>quic</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether QUIC is supported.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>typescript</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-str">&quot;strip&quot;</span></code></td><td>Erasable TypeScript mode.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr></tbody></table></div>

### ProcessReadableStream

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ProcessReadableStream {
  <span class="vael-tok-kw">readonly</span> fd: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> isTTY?: <span class="vael-tok-kw">boolean</span>;
  setEncoding(encoding: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">this</span>;
  read(size?: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">unknown</span>;
  pause(): <span class="vael-tok-kw">this</span>;
  resume(): <span class="vael-tok-kw">this</span>;
  on(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  once(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  off(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  [Symbol.asyncIterator](): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/AsyncIterator" target="_blank" rel="noopener">AsyncIterableIterator</a>&lt;<span class="vael-tok-kw">any</span>&gt;;
}</code></pre>

Standard input stream interface exposed as `process.stdin`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>fd</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>File descriptor number (<code>0</code> for stdin).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>isTTY</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether the stream is connected to an interactive terminal (TTY).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### ProcessReadableStream.setEncoding

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>setEncoding(encoding: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Set character encoding for decoded data events.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>encoding</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdin } from "node:process";

stdin.setEncoding("utf8");
```

#### ProcessReadableStream.read

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>read(size?: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">unknown</span>;</code></pre>

Read buffered data synchronously if available.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>size</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdin } from "node:process";

const chunk = stdin.read(64);
console.log(chunk);
```

#### ProcessReadableStream.pause

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>pause(): <span class="vael-tok-kw">this</span>;</code></pre>

Pause data events.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdin } from "node:process";

stdin.pause();
```

#### ProcessReadableStream.resume

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>resume(): <span class="vael-tok-kw">this</span>;</code></pre>

Resume data events.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdin } from "node:process";

stdin.resume();
```

#### ProcessReadableStream.on

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>on(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Register a stream event listener.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdin } from "node:process";

stdin.on("data", (chunk) => console.log(chunk));
```

#### ProcessReadableStream.once

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>once(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Register a one-time stream event listener.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdin } from "node:process";

stdin.once("end", () => console.log("EOF"));
```

#### ProcessReadableStream.off

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>off(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Remove a stream event listener.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdin } from "node:process";

const onData = (chunk: unknown) => console.log(chunk);
stdin.on("data", onData);
stdin.off("data", onData);
```

#### ProcessReadableStream.[Symbol.asyncIterator]

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>[Symbol.asyncIterator](): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/AsyncIterator" target="_blank" rel="noopener">AsyncIterableIterator</a>&lt;<span class="vael-tok-kw">any</span>&gt;;</code></pre>

Iterate asynchronously over stdin chunks.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/AsyncIterator" target="_blank" rel="noopener">AsyncIterableIterator</a>&lt;<span class="vael-tok-kw">any</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdin } from "node:process";

for await (const chunk of stdin) {
  console.log(chunk);
}
```

### ProcessWritableStream

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ProcessWritableStream {
  <span class="vael-tok-kw">readonly</span> fd: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> isTTY?: <span class="vael-tok-kw">boolean</span>;
  getColorDepth?(env?: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;): <span class="vael-tok-kw">number</span>;
  hasColors?(count?: <span class="vael-tok-kw">number</span>, env?: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;): <span class="vael-tok-kw">boolean</span>;
  hasColors?(env?: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;): <span class="vael-tok-kw">boolean</span>;
  columns?: <span class="vael-tok-kw">number</span>;
  rows?: <span class="vael-tok-kw">number</span>;
  getWindowSize?(): [<span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span>, <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span>];
  cursorTo?(x: <span class="vael-tok-kw">number</span>, y?: <span class="vael-tok-kw">number</span> | (() =&gt; <span class="vael-tok-kw">void</span>), callback?: () =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;
  moveCursor?(dx: <span class="vael-tok-kw">number</span>, dy: <span class="vael-tok-kw">number</span>, callback?: () =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;
  clearLine?(dir: -<span class="vael-tok-num">1</span> | <span class="vael-tok-num">0</span> | <span class="vael-tok-num">1</span>, callback?: () =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;
  clearScreenDown?(callback?: () =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;
  write(chunk: <span class="vael-tok-kw">string</span> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array" target="_blank" rel="noopener">Uint8Array</a> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/API/ArrayBufferView" target="_blank" rel="noopener">ArrayBufferView</a>, callback?: (err?: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a> | <span class="vael-tok-kw">null</span>) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;
  write(
      chunk: <span class="vael-tok-kw">string</span>,
      encoding: <span class="vael-tok-kw">string</span>,
      callback?: (err?: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a> | <span class="vael-tok-kw">null</span>) =&gt; <span class="vael-tok-kw">void</span>,
    ): <span class="vael-tok-kw">boolean</span>;
  on(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  once(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  off(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
}</code></pre>

Standard output/error stream interface exposed as `process.stdout` and `process.stderr`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>fd</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>File descriptor number (<code>1</code> for stdout, <code>2</code> for stderr).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>isTTY</code> <span class="vael-pill vael-pill-opt">readonly</span> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether the stream is connected to an interactive terminal (TTY).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>columns</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Terminal column width when <code>isTTY</code> is <code>true</code>; refreshed on resize.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>rows</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Terminal row height when <code>isTTY</code> is <code>true</code>; refreshed on resize.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### ProcessWritableStream.getColorDepth

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>getColorDepth?(env?: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;): <span class="vael-tok-kw">number</span>;</code></pre>

Color depth in bits; available when connected to a TTY.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>env</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdout } from "node:process";
console.log(stdout.getColorDepth?.());
```

#### ProcessWritableStream.hasColors

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>hasColors?(count?: <span class="vael-tok-kw">number</span>, env?: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;): <span class="vael-tok-kw">boolean</span>;
hasColors?(env?: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;): <span class="vael-tok-kw">boolean</span>;</code></pre>

Whether at least `count` colors are supported; available on a TTY.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Overload 1 — <code>hasColors(count?, env?)</code></div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>count</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>env</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Overload 2 — <code>hasColors(env?)</code></div><p>Whether at least 16 colors are supported with the given environment.</p><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>env</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></div></div>

<div class="vael-api-sublabel">Examples</div>

```ts
import { stdout } from "node:process";
console.log(stdout.hasColors?.(256));
```

```ts
import { stdout } from "node:process";
console.log(stdout.hasColors?.({ TERM: "dumb" }));
```

#### ProcessWritableStream.getWindowSize

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span></div>
<pre class="vael-sig"><code>getWindowSize?(): [<span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span>, <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span>];</code></pre>

Current `[columns, rows]` terminal size; available on a TTY.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">[<span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span>, <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span>]</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { getWindowSize } from "node:process";

console.log(stdout.getWindowSize?.());
```

#### ProcessWritableStream.cursorTo

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span></div>
<pre class="vael-sig"><code>cursorTo?(x: <span class="vael-tok-kw">number</span>, y?: <span class="vael-tok-kw">number</span> | (() =&gt; <span class="vael-tok-kw">void</span>), callback?: () =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;</code></pre>

Move the cursor to absolute coordinates; available on a TTY.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>x</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>y</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span> | (() =&gt; <span class="vael-tok-kw">void</span>)</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>callback</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { cursorTo } from "node:process";

stdout.cursorTo?.(0, 0);
```

#### ProcessWritableStream.moveCursor

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span></div>
<pre class="vael-sig"><code>moveCursor?(dx: <span class="vael-tok-kw">number</span>, dy: <span class="vael-tok-kw">number</span>, callback?: () =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;</code></pre>

Move the cursor relative to its current position; available on a TTY.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>dx</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>dy</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>callback</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { moveCursor } from "node:process";

stdout.moveCursor?.(1, 0);
```

#### ProcessWritableStream.clearLine

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span></div>
<pre class="vael-sig"><code>clearLine?(dir: -<span class="vael-tok-num">1</span> | <span class="vael-tok-num">0</span> | <span class="vael-tok-num">1</span>, callback?: () =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;</code></pre>

Clear the current line in the specified direction; available on a TTY.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>dir</code></td><td><code class="vael-type-inline">-<span class="vael-tok-num">1</span> | <span class="vael-tok-num">0</span> | <span class="vael-tok-num">1</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>callback</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { clearLine } from "node:process";

stdout.clearLine?.(0);
```

#### ProcessWritableStream.clearScreenDown

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span></div>
<pre class="vael-sig"><code>clearScreenDown?(callback?: () =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;</code></pre>

Clear the screen from the cursor downward; available on a TTY.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>callback</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { clearScreenDown } from "node:process";

stdout.clearScreenDown?.();
```

#### ProcessWritableStream.write

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>write(chunk: <span class="vael-tok-kw">string</span> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array" target="_blank" rel="noopener">Uint8Array</a> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/API/ArrayBufferView" target="_blank" rel="noopener">ArrayBufferView</a>, callback?: (err?: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a> | <span class="vael-tok-kw">null</span>) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">boolean</span>;
write(
  chunk: <span class="vael-tok-kw">string</span>,
  encoding: <span class="vael-tok-kw">string</span>,
  callback?: (err?: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a> | <span class="vael-tok-kw">null</span>) =&gt; <span class="vael-tok-kw">void</span>,
): <span class="vael-tok-kw">boolean</span>;</code></pre>

Write string or byte data to the stream.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Overload 1 — <code>write(chunk, callback?)</code></div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>chunk</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array" target="_blank" rel="noopener">Uint8Array</a> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/API/ArrayBufferView" target="_blank" rel="noopener">ArrayBufferView</a></code></td><td>String or byte view to write.</td></tr><tr><td><code>callback</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(err?: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a> | <span class="vael-tok-kw">null</span>) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Optional completion callback.</td></tr></tbody></table><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code> — Always <code>true</code>: VaelJS stdio writes are synchronous and unbuffered, so backpressure is never signalled.</div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Overload 2 — <code>write(chunk, encoding, callback?)</code></div><p>Write string data with an explicit encoding to the stream.</p><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>chunk</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>String to write.</td></tr><tr><td><code>encoding</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Character encoding.</td></tr><tr><td><code>callback</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(err?: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a> | <span class="vael-tok-kw">null</span>) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Optional completion callback.</td></tr></tbody></table><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code> — Always <code>true</code>: VaelJS stdio writes are synchronous and unbuffered, so backpressure is never signalled.</div></div>

<div class="vael-api-sublabel">Examples</div>

```ts
import { stdout } from "node:process";

stdout.write("hello\n");
```

```ts
import { stdout } from "node:process";

stdout.write("hello\n", "utf8", () => {
  console.log("flushed");
});
```

#### ProcessWritableStream.on

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>on(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Register a stream event listener.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdout } from "node:process";

stdout.on("drain", () => console.log("drained"));
```

#### ProcessWritableStream.once

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>once(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Register a one-time stream event listener.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stderr } from "node:process";

stderr.once("drain", () => console.log("stderr ready"));
```

#### ProcessWritableStream.off

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span></div>
<pre class="vael-sig"><code>off(eventName: <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span>, listener: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Remove a stream event listener.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>eventName</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">symbol</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { stdout } from "node:process";

const onDrain = () => {};
stdout.on("drain", onDrain);
stdout.off("drain", onDrain);
```

### ProcessObject

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ProcessObject {
  <span class="vael-tok-kw">readonly</span> [Symbol.toStringTag]: <span class="vael-tok-str">&quot;process&quot;</span>;
  <span class="vael-tok-kw">readonly</span> argv: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#argv">argv</a>;
  <span class="vael-tok-kw">readonly</span> argv0: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#argv0">argv0</a>;
  <span class="vael-tok-kw">readonly</span> execPath: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#execpath">execPath</a>;
  <span class="vael-tok-kw">readonly</span> execArgv: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#execargv">execArgv</a>;
  cwd: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#cwd">cwd</a>;
  chdir: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#chdir">chdir</a>;
  <span class="vael-tok-kw">readonly</span> env: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#env">env</a>;
  exit: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#exit">exit</a>;
  exitCode: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span>;
  <span class="vael-tok-kw">readonly</span> platform: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#platform">platform</a>;
  <span class="vael-tok-kw">readonly</span> arch: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#arch">arch</a>;
  <span class="vael-tok-kw">readonly</span> pid: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#pid">pid</a>;
  getuid?: () =&gt; <span class="vael-tok-kw">number</span>;
  geteuid?: () =&gt; <span class="vael-tok-kw">number</span>;
  getgid?: () =&gt; <span class="vael-tok-kw">number</span>;
  getegid?: () =&gt; <span class="vael-tok-kw">number</span>;
  getgroups?: () =&gt; <span class="vael-tok-kw">number</span>[];
  <span class="vael-tok-kw">readonly</span> ppid: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#ppid">ppid</a>;
  umask: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#umask">umask</a>;
  kill: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#kill">kill</a>;
  memoryUsage: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#memoryusage">memoryUsage</a>;
  cpuUsage: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#cpuusage">cpuUsage</a>;
  resourceUsage: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#resourceusage">resourceUsage</a>;
  threadCpuUsage: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#threadcpuusage">threadCpuUsage</a>;
  availableMemory: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#availablememory">availableMemory</a>;
  constrainedMemory: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#constrainedmemory">constrainedMemory</a>;
  <span class="vael-tok-kw">readonly</span> release: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#release">release</a>;
  <span class="vael-tok-kw">readonly</span> config: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#config">config</a>;
  <span class="vael-tok-kw">readonly</span> allowedNodeEnvironmentFlags: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#allowednodeenvironmentflags">allowedNodeEnvironmentFlags</a>;
  title: <span class="vael-tok-kw">string</span>;
  abort: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#abort">abort</a>;
  reallyExit: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#reallyexit">reallyExit</a>;
  openStdin: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#openstdin">openStdin</a>;
  loadEnvFile: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#loadenvfile">loadEnvFile</a>;
  hasUncaughtExceptionCaptureCallback: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#hasuncaughtexceptioncapturecallback">hasUncaughtExceptionCaptureCallback</a>;
  setUncaughtExceptionCaptureCallback: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#setuncaughtexceptioncapturecallback">setUncaughtExceptionCaptureCallback</a>;
  addUncaughtExceptionCaptureCallback: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#adduncaughtexceptioncapturecallback">addUncaughtExceptionCaptureCallback</a>;
  getActiveResourcesInfo: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#getactiveresourcesinfo">getActiveResourcesInfo</a>;
  <span class="vael-tok-kw">readonly</span> debugPort: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#debugport">debugPort</a>;
  binding: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#binding">binding</a>;
  execve: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#execve">execve</a>;
  <span class="vael-tok-kw">readonly</span> moduleLoadList: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#moduleloadlist">moduleLoadList</a>;
  ref: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#ref">ref</a>;
  unref: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#unref">unref</a>;
  <span class="vael-tok-kw">readonly</span> channel: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#channel">channel</a>;
  <span class="vael-tok-kw">readonly</span> permission: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#permission">permission</a>;
  <span class="vael-tok-kw">readonly</span> report: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#report">report</a>;
  setuid?: (uid: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">void</span>;
  seteuid?: (uid: <span class="vael-tok-kw">number</span>) =&gt; <span class="vael-tok-kw">void</span>;
  setgid?: (gid: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">void</span>;
  setegid?: (gid: <span class="vael-tok-kw">number</span>) =&gt; <span class="vael-tok-kw">void</span>;
  setgroups?: (groups: <span class="vael-tok-kw">number</span>[]) =&gt; <span class="vael-tok-kw">void</span>;
  initgroups?: (user: <span class="vael-tok-kw">string</span>, gid: <span class="vael-tok-kw">number</span>) =&gt; <span class="vael-tok-kw">void</span>;
  prependListener: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#prependlistener">prependListener</a>;
  prependOnceListener: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#prependoncelistener">prependOnceListener</a>;
  rawListeners: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#rawlisteners">rawListeners</a>;
  <span class="vael-tok-kw">readonly</span> version: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#version">version</a>;
  <span class="vael-tok-kw">readonly</span> versions: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#versions">versions</a>;
  <span class="vael-tok-kw">readonly</span> features: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#features">features</a>;
  <span class="vael-tok-kw">readonly</span> hrtime: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#hrtime-1">hrtime</a>;
  <span class="vael-tok-kw">readonly</span> stdin: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#stdin">stdin</a>;
  <span class="vael-tok-kw">readonly</span> stdout: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#stdout">stdout</a>;
  <span class="vael-tok-kw">readonly</span> stderr: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#stderr">stderr</a>;
  nextTick: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#nexttick">nextTick</a>;
  uptime: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#uptime">uptime</a>;
  on: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#on">on</a>;
  once: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#once">once</a>;
  off: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#off">off</a>;
  emit: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#emit">emit</a>;
  addListener: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#addlistener">addListener</a>;
  removeListener: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#removelistener">removeListener</a>;
  removeAllListeners: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#removealllisteners">removeAllListeners</a>;
  listeners: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#listeners">listeners</a>;
  listenerCount: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#listenercount">listenerCount</a>;
  getBuiltinModule: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#getbuiltinmodule">getBuiltinModule</a>;
  <span class="vael-tok-kw">readonly</span> sourceMapsEnabled: <span class="vael-tok-kw">boolean</span>;
  setSourceMapsEnabled: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#setsourcemapsenabled">setSourceMapsEnabled</a>;
  emitWarning: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#emitwarning">emitWarning</a>;
  dlopen: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#dlopen">dlopen</a>;
}</code></pre>

Full `process` object type exported as the default export of `"node:process"`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>[Symbol.toStringTag]</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-str">&quot;process&quot;</span></code></td><td>The Node process brand (<code>Object.prototype.toString.call(process)</code>).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>argv</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#argv">argv</a></code></td><td>Command-line arguments passed to the runtime.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>argv0</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#argv0">argv0</a></code></td><td>Original value of <code>argv[0]</code> passed at startup.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>execPath</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#execpath">execPath</a></code></td><td>Absolute pathname of the executable that started the runtime.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>execArgv</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#execargv">execArgv</a></code></td><td>Runtime-specific command-line flags passed before the script path.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>cwd</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#cwd">cwd</a></code></td><td>Return the current working directory.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>chdir</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#chdir">chdir</a></code></td><td>Change the current working directory.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>env</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#env">env</a></code></td><td>Live environment variable map.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>exit</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#exit">exit</a></code></td><td>Terminate the process synchronously.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>exitCode</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span></code></td><td>Exit code used when the process exits normally.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>platform</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#platform">platform</a></code></td><td>Operating system platform identifier.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>arch</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#arch">arch</a></code></td><td>CPU architecture identifier.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>pid</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#pid">pid</a></code></td><td>Current process ID.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>getuid</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; <span class="vael-tok-kw">number</span></code></td><td>Return the numeric real user ID on Unix (<code>undefined</code> on Windows).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></td></tr><tr><td><code>geteuid</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; <span class="vael-tok-kw">number</span></code></td><td>Return the numeric effective user ID on Unix (<code>undefined</code> on Windows).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></td></tr><tr><td><code>getgid</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; <span class="vael-tok-kw">number</span></code></td><td>Return the numeric real group ID on Unix (<code>undefined</code> on Windows).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></td></tr><tr><td><code>getegid</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; <span class="vael-tok-kw">number</span></code></td><td>Return the numeric effective group ID on Unix (<code>undefined</code> on Windows).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></td></tr><tr><td><code>getgroups</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; <span class="vael-tok-kw">number</span>[]</code></td><td>Return supplementary group IDs on Unix (<code>undefined</code> on Windows).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.21</span></td></tr><tr><td><code>ppid</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#ppid">ppid</a></code></td><td>Parent process ID.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>umask</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#umask">umask</a></code></td><td>Read or set the file mode creation mask.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>kill</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#kill">kill</a></code></td><td>Send a signal to a process.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>memoryUsage</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#memoryusage">memoryUsage</a></code></td><td>Return memory usage statistics.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>cpuUsage</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#cpuusage">cpuUsage</a></code></td><td>Return CPU time usage.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>resourceUsage</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#resourceusage">resourceUsage</a></code></td><td>Return resource usage.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>threadCpuUsage</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#threadcpuusage">threadCpuUsage</a></code></td><td>Return thread CPU time usage.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>availableMemory</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#availablememory">availableMemory</a></code></td><td>Return available system memory.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>constrainedMemory</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#constrainedmemory">constrainedMemory</a></code></td><td>Return constrained memory.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>release</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#release">release</a></code></td><td>Release information.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>config</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#config">config</a></code></td><td>Build configuration.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>allowedNodeEnvironmentFlags</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#allowednodeenvironmentflags">allowedNodeEnvironmentFlags</a></code></td><td>Allowed environment flags.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>title</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Process title.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>abort</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#abort">abort</a></code></td><td>Abort with SIGABRT.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>reallyExit</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#reallyexit">reallyExit</a></code></td><td>Exit without exit events.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>openStdin</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#openstdin">openStdin</a></code></td><td>Return <code>process.stdin</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>loadEnvFile</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#loadenvfile">loadEnvFile</a></code></td><td>Load a dotenv file into <code>process.env</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>hasUncaughtExceptionCaptureCallback</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#hasuncaughtexceptioncapturecallback">hasUncaughtExceptionCaptureCallback</a></code></td><td>Whether an uncaught-exception capture callback is registered.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>setUncaughtExceptionCaptureCallback</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#setuncaughtexceptioncapturecallback">setUncaughtExceptionCaptureCallback</a></code></td><td>Set the uncaught-exception capture callback.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>addUncaughtExceptionCaptureCallback</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#adduncaughtexceptioncapturecallback">addUncaughtExceptionCaptureCallback</a></code></td><td>Add an uncaught-exception capture callback.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>getActiveResourcesInfo</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#getactiveresourcesinfo">getActiveResourcesInfo</a></code></td><td>Active resource names (empty in VaelJS).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>debugPort</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#debugport">debugPort</a></code></td><td>Inspector port.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>binding</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#binding">binding</a></code></td><td>Legacy binding access (always throws).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>execve</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#execve">execve</a></code></td><td>Replace process image (unsupported).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>moduleLoadList</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#moduleloadlist">moduleLoadList</a></code></td><td>Internal module load list.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>ref</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#ref">ref</a></code></td><td>No-op handle ref.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>unref</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#unref">unref</a></code></td><td>No-op handle unref.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>channel</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#channel">channel</a></code></td><td>IPC channel (<code>undefined</code> without IPC).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>permission</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#permission">permission</a></code></td><td>Permission model handle (<code>undefined</code> in VaelJS).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>report</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#report">report</a></code></td><td>Diagnostic report helpers.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>setuid</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(uid: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Set real user ID on Unix.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>seteuid</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(uid: <span class="vael-tok-kw">number</span>) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Set effective user ID on Unix.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>setgid</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(gid: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Set real group ID on Unix.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>setegid</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(gid: <span class="vael-tok-kw">number</span>) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Set effective group ID on Unix.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>setgroups</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(groups: <span class="vael-tok-kw">number</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Set supplementary groups on Unix.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>initgroups</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(user: <span class="vael-tok-kw">string</span>, gid: <span class="vael-tok-kw">number</span>) =&gt; <span class="vael-tok-kw">void</span></code></td><td>Initialize supplementary groups on Unix.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>prependListener</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#prependlistener">prependListener</a></code></td><td>Prepend a process event listener.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>prependOnceListener</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#prependoncelistener">prependOnceListener</a></code></td><td>Prepend a one-time process event listener.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>rawListeners</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#rawlisteners">rawListeners</a></code></td><td>Return raw process event listeners.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>version</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#version">version</a></code></td><td>Runtime Node-compatibility version string.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>versions</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#versions">versions</a></code></td><td>Runtime component version map.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>features</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#features">features</a></code></td><td>Frozen runtime capability flags.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>hrtime</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#hrtime-1">hrtime</a></code></td><td>High-resolution timer function with <code>.bigint()</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.0</span></td></tr><tr><td><code>stdin</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#stdin">stdin</a></code></td><td>Standard input stream.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>stdout</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#stdout">stdout</a></code></td><td>Standard output stream.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>stderr</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#stderr">stderr</a></code></td><td>Standard error stream.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>nextTick</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#nexttick">nextTick</a></code></td><td>Schedule a callback on the next-tick queue.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>uptime</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#uptime">uptime</a></code></td><td>Return process uptime in seconds.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>on</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#on">on</a></code></td><td>Register a process event listener.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>once</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#once">once</a></code></td><td>Register a one-time process event listener.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>off</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#off">off</a></code></td><td>Remove a process event listener.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>emit</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#emit">emit</a></code></td><td>Emit an event on <code>process</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>addListener</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#addlistener">addListener</a></code></td><td>Alias for <code>on</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>removeListener</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#removelistener">removeListener</a></code></td><td>Alias for <code>off</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>removeAllListeners</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#removealllisteners">removeAllListeners</a></code></td><td>Remove all listeners for an event or all events.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>listeners</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#listeners">listeners</a></code></td><td>Return registered listeners for an event.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>listenerCount</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#listenercount">listenerCount</a></code></td><td>Return listener count for an event.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.2</span></td></tr><tr><td><code>getBuiltinModule</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#getbuiltinmodule">getBuiltinModule</a></code></td><td>Resolve a built-in module object without throwing on unknown specifiers.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>sourceMapsEnabled</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Compatibility boolean flag indicating <code>setSourceMapsEnabled</code> state (no runtime source-map rewriting is performed).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>setSourceMapsEnabled</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#setsourcemapsenabled">setSourceMapsEnabled</a></code></td><td>Set the compatibility boolean flag returned by <code>process.sourceMapsEnabled</code> (no runtime source-map rewriting is performed).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>emitWarning</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#emitwarning">emitWarning</a></code></td><td>Emit a process warning event and write formatted warning output to <code>stderr</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>dlopen</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#dlopen">dlopen</a></code></td><td>Load a trusted native addon into <code>module.exports</code>. Only available on V8 builds compiled with the opt-in <code>native-addons</code> feature and <code>--allow-native</code>; otherwise throws <code>ERR_NATIVE_NOT_BUILT</code> (V8) or <code>ERR_NATIVE_UNSUPPORTED_ENGINE</code> (Lite).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.17</span></td></tr></tbody></table></div>

### ProcessWarningOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.14</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> ProcessWarningOptions {
  <span class="vael-tok-kw">type</span>?: <span class="vael-tok-kw">string</span>;
  code?: <span class="vael-tok-kw">string</span>;
  detail?: <span class="vael-tok-kw">string</span>;
  ctor?: (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>;
}</code></pre>

Options accepted by emitWarning.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>type</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Warning constructor/name string (defaults to <code>&quot;Warning&quot;</code>).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>code</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Optional warning identifier code.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>detail</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Optional multi-line explanation appended to stderr output.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr><tr><td><code>ctor</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span></code></td><td>Function frame omitted from stack trace capture.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.14</span></td></tr></tbody></table></div>

## Constants

### argv

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> argv: <span class="vael-tok-kw">string</span>[];</code></pre>

In CLI scripts: `[execPath, absolute script path | URL | "[eval]", ...args]`.
Runtime flags and CLI separators consumed by the runtime are excluded.
Non-Unicode OS arguments and script paths are converted to UTF-8 lossily;
invalid sequences are replaced with U+FFFD.

### env

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> env: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;;</code></pre>

Live environment variable map.

Supports reading, setting (values are coerced to strings), checking with
`in`, enumerating keys, and deleting entries within the runtime context.

### exitCode

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">let</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">let</span> exitCode: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span>;</code></pre>

Exit code to use when the process exits normally. `undefined`/`null`
clears it; numbers and numeric strings must be safe integers.

### platform

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> platform: <span class="vael-tok-kw">string</span>;</code></pre>

Operating system platform identifier (such as `"linux"`, `"darwin"`, or `"win32"`).

### arch

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> arch: <span class="vael-tok-kw">string</span>;</code></pre>

CPU architecture identifier (such as `"x64"` or `"arm64"`).

### pid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> pid: <span class="vael-tok-kw">number</span>;</code></pre>

Current process ID.

### getuid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.21</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> getuid: (() =&gt; <span class="vael-tok-kw">number</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Return the numeric real user ID of the current process on Unix.

On Windows this API is unavailable (`undefined`), matching Node.js.

<div class="vael-api-sublabel">Example</div>

```ts
import { getuid } from "node:process";

if (typeof getuid === "function") {
  console.log(getuid());
}
```

### geteuid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.21</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> geteuid: (() =&gt; <span class="vael-tok-kw">number</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Return the numeric effective user ID of the current process on Unix.

On Windows this API is unavailable (`undefined`), matching Node.js.

<div class="vael-api-sublabel">Example</div>

```ts
import { geteuid } from "node:process";

if (typeof geteuid === "function") {
  console.log(geteuid());
}
```

### getgid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.21</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> getgid: (() =&gt; <span class="vael-tok-kw">number</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Return the numeric real group ID of the current process on Unix.

On Windows this API is unavailable (`undefined`), matching Node.js.

<div class="vael-api-sublabel">Example</div>

```ts
import { getgid } from "node:process";

if (typeof getgid === "function") {
  console.log(getgid());
}
```

### getegid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.21</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> getegid: (() =&gt; <span class="vael-tok-kw">number</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Return the numeric effective group ID of the current process on Unix.

On Windows this API is unavailable (`undefined`), matching Node.js.

<div class="vael-api-sublabel">Example</div>

```ts
import { getegid } from "node:process";

if (typeof getegid === "function") {
  console.log(getegid());
}
```

### getgroups

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.21</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> getgroups: (() =&gt; <span class="vael-tok-kw">number</span>[]) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Return the supplementary group IDs of the current process on Unix.

On Windows this API is unavailable (`undefined`), matching Node.js.

<div class="vael-api-sublabel">Example</div>

```ts
import { getgroups } from "node:process";

if (typeof getgroups === "function") {
  console.log(getgroups());
}
```

### ppid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ppid: <span class="vael-tok-kw">number</span>;</code></pre>

Parent process ID (`0` when unavailable).

### release

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> release: <a class="vael-type-link" href="#processrelease">ProcessRelease</a>;</code></pre>

Node release information (VaelJS reports the `node` compatibility
surface with empty LTS/URL fields).

### config

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> config: <a class="vael-type-link" href="#processconfig">ProcessConfig</a>;</code></pre>

Build-time configuration variables (supported subset).

### allowedNodeEnvironmentFlags

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> allowedNodeEnvironmentFlags: ReadonlySet&lt;<span class="vael-tok-kw">string</span>&gt;;</code></pre>

Flags allowed in `NODE_OPTIONS`-style environment variables.

### title

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">let</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">let</span> title: <span class="vael-tok-kw">string</span>;</code></pre>

Process title (settable; stored in-process only).

### debugPort

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> debugPort: <span class="vael-tok-kw">number</span>;</code></pre>

Inspector port (no inspector is attached in VaelJS).

### moduleLoadList

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> moduleLoadList: <span class="vael-tok-kw">string</span>[];</code></pre>

Internal module load list (empty in VaelJS).

### channel

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> channel: <span class="vael-tok-kw">unknown</span>;</code></pre>

IPC channel; `undefined` when not spawned with IPC.

### permission

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> permission: { has(permission: <span class="vael-tok-kw">string</span>, path?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">boolean</span> } | <span class="vael-tok-kw">undefined</span>;</code></pre>

Permission model handle; `undefined` (model not enabled) in VaelJS.

### report

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> report: {
  getReport(): <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">unknown</span>&gt;;
  writeReport(filename?: <span class="vael-tok-kw">string</span>, error?: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a>): <span class="vael-tok-kw">string</span>;
  directory: <span class="vael-tok-kw">string</span>;
  filename: <span class="vael-tok-kw">string</span>;
  compact: <span class="vael-tok-kw">boolean</span>;
  excludeNetwork: <span class="vael-tok-kw">boolean</span>;
  signal: <span class="vael-tok-kw">string</span>;
  reportOnFatalError: <span class="vael-tok-kw">boolean</span>;
  reportOnSignal: <span class="vael-tok-kw">boolean</span>;
  reportOnUncaughtException: <span class="vael-tok-kw">boolean</span>;
  excludeEnv: <span class="vael-tok-kw">boolean</span>;
};</code></pre>

Diagnostic report helpers (minimal snapshot).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>directory</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>filename</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>compact</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>excludeNetwork</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>signal</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>reportOnFatalError</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>reportOnSignal</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>reportOnUncaughtException</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr><tr><td><code>excludeEnv</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.24</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### report.getReport

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span></div>
<pre class="vael-sig"><code>getReport(): <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">unknown</span>&gt;;</code></pre>

Return a diagnostic report snapshot.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">unknown</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { report } from "node:process";

console.log(Object.keys(report.getReport()));
```

#### report.writeReport

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span></div>
<pre class="vael-sig"><code>writeReport(filename?: <span class="vael-tok-kw">string</span>, error?: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a>): <span class="vael-tok-kw">string</span>;</code></pre>

Write a diagnostic report; returns the filename (empty in VaelJS).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>filename</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>error</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { report } from "node:process";

console.log(report.writeReport());
```

### setuid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> setuid: ((uid: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">void</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Set the real user ID (number or username) on Unix; `undefined` on Windows.

### seteuid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> seteuid: ((uid: <span class="vael-tok-kw">number</span>) =&gt; <span class="vael-tok-kw">void</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Set the effective user ID on Unix; `undefined` on Windows.

### setgid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> setgid: ((gid: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">void</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Set the real group ID (number or group name) on Unix; `undefined` on Windows.

### setegid

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> setegid: ((gid: <span class="vael-tok-kw">number</span>) =&gt; <span class="vael-tok-kw">void</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Set the effective group ID on Unix; `undefined` on Windows.

### setgroups

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> setgroups: ((groups: <span class="vael-tok-kw">number</span>[]) =&gt; <span class="vael-tok-kw">void</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Set supplementary group IDs on Unix; `undefined` on Windows.

### initgroups

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.24</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> initgroups: ((user: <span class="vael-tok-kw">string</span>, gid: <span class="vael-tok-kw">number</span>) =&gt; <span class="vael-tok-kw">void</span>) | <span class="vael-tok-kw">undefined</span>;</code></pre>

Initialize supplementary groups for a user on Unix; `undefined` on Windows.

### version

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> version: <span class="vael-tok-kw">string</span>;</code></pre>

Runtime Node-compatibility version string (for example `"v22.0.0"`).

### versions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> versions: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#readonlytype" target="_blank" rel="noopener">Readonly</a>&lt;<a class="vael-type-link" href="#processversions">ProcessVersions</a>&gt;;</code></pre>

Runtime component version map (includes `node`, `vjs` and `vaeljs` on
both engines, plus `v8` on V8 or `quickjs` on Lite).

### features

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.14</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> features: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#readonlytype" target="_blank" rel="noopener">Readonly</a>&lt;<a class="vael-type-link" href="#processfeatures">ProcessFeatures</a>&gt;;</code></pre>

Frozen runtime capability flags (`process.features`).

### hrtime

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> hrtime: <a class="vael-type-link" href="#hrtime">HrTime</a>;</code></pre>

High-resolution timer function with `.bigint()`.

### stdin

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> stdin: <a class="vael-type-link" href="#processreadablestream">ProcessReadableStream</a>;</code></pre>

Standard input stream (`fd 0`).

### stdout

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> stdout: <a class="vael-type-link" href="#processwritablestream">ProcessWritableStream</a>;</code></pre>

Standard output stream (`fd 1`).

### stderr

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> stderr: <a class="vael-type-link" href="#processwritablestream">ProcessWritableStream</a>;</code></pre>

Standard error stream (`fd 2`).

### argv0

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> argv0: <span class="vael-tok-kw">string</span>;</code></pre>

Original value of `argv[0]` passed when the runtime started.

### execPath

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> execPath: <span class="vael-tok-kw">string</span>;</code></pre>

Absolute pathname of the executable that started the runtime.

### execArgv

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.2</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> execArgv: <span class="vael-tok-kw">readonly</span> <span class="vael-tok-kw">string</span>[];</code></pre>

Runtime-specific command-line options passed before the script path.

### sourceMapsEnabled

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.14</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> sourceMapsEnabled: <span class="vael-tok-kw">boolean</span>;</code></pre>

Compatibility boolean flag set by setSourceMapsEnabled.

Tracks boolean state only; VaelJS performs no runtime source-map stack
trace rewriting when toggled.

## Default Export

### default export

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">default</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.0</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">const</span> _default: <a class="vael-type-link" href="#processobject">ProcessObject</a>;
<span class="vael-tok-kw">export</span> <span class="vael-tok-kw">default</span> _default;</code></pre>

Default export object providing the `node:process` API.

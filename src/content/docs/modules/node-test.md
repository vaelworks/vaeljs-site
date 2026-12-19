---
title: "node:test"
description: "Node-compatible test registration, hooks, subtests, and function mocking."
---

Node-compatible test registration, hooks, subtests, and function mocking.

<div class="vael-api-header-card">
  <div class="vael-api-header-row">
    <span class="vael-api-spec"><code>import ... from "node:test"</code></span>
    <div class="vael-api-pills"><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span> <span class="vael-pill vael-pill-v8">vjs (V8)</span> <span class="vael-pill vael-pill-lite">vjs-lite (QuickJS)</span></div>
  </div>
  <div class="vael-api-feature"><strong>Cargo feature:</strong> <code>node-compat</code> (enabled by default; disable with <code>--no-node-compat</code>)</div>
  <div class="vael-api-note">Node-compatible test registration, hooks, subtests, and function mocking integrated into CLI <code>test</code> runs on <code>vjs</code> and native <code>vjs-lite</code>; not available on <code>wasm32</code>.</div>
</div>

<div class="vael-api-toc">
<div class="vael-api-toc-title">API Symbols</div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Functions (3)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#run"><div class="vael-api-toc-name"><code>run</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Programmatic runner. Returns an async iterable of <code>TestEvent</code>s (or reporter output chunks when <code>reporter</code> is given). With no <code>files</code>, it...</div></a>
<a class="vael-api-toc-item" href="#gettestcontext"><div class="vael-api-toc-name"><code>getTestContext</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Return the context of the currently running test/suite, if any.</div></a>
<a class="vael-api-toc-item" href="#expectfailure"><div class="vael-api-toc-name"><code>expectFailure</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Register a test expected to fail.</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Interfaces (18)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#testoptions"><div class="vael-api-toc-name"><code>TestOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#testcontext"><div class="vael-api-toc-name"><code>TestContext</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#testcontextextras"><div class="vael-api-toc-name"><code>TestContextExtras</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#registertest"><div class="vael-api-toc-name"><code>RegisterTest</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#testregistration"><div class="vael-api-toc-name"><code>TestRegistration</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#suitecontext"><div class="vael-api-toc-name"><code>SuiteContext</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#registersuite"><div class="vael-api-toc-name"><code>RegisterSuite</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#suiteregistration"><div class="vael-api-toc-name"><code>SuiteRegistration</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#mockcall"><div class="vael-api-toc-name"><code>MockCall</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#mockcontext"><div class="vael-api-toc-name"><code>MockContext</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#mockfunctionoptions"><div class="vael-api-toc-name"><code>MockFunctionOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#mockmethodoptions"><div class="vael-api-toc-name"><code>MockMethodOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#mocktimers"><div class="vael-api-toc-name"><code>MockTimers</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Fake-timers controller exposed as <code>mock.timers</code>.</div></a>
<a class="vael-api-toc-item" href="#mocktracker"><div class="vael-api-toc-name"><code>MockTracker</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#snapshot"><div class="vael-api-toc-name"><code>Snapshot</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Snapshot configuration object exposed as the <code>snapshot</code> export.</div></a>
<a class="vael-api-toc-item" href="#runoptions"><div class="vael-api-toc-name"><code>RunOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Options accepted by <code>run()</code>.</div></a>
<a class="vael-api-toc-item" href="#testevent"><div class="vael-api-toc-name"><code>TestEvent</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Event emitted by the standalone runner / <code>run()</code> stream.</div></a>
<a class="vael-api-toc-item" href="#testsstream"><div class="vael-api-toc-name"><code>TestsStream</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Stream returned by <code>run()</code> (and by <code>TestsStream.compose()</code>): an async iterable of test events (or reporter chunks) with EventEmitter- sty...</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Type Aliases (6)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#hookoptions"><div class="vael-api-toc-name"><code>HookOptions</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#testfn"><div class="vael-api-toc-name"><code>TestFn</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#suitefn"><div class="vael-api-toc-name"><code>SuiteFn</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Suite callback. May be async: children registered after an <code>await</code> belong to the suite on engines with async-context propagation (QuickJS...</div></a>
<a class="vael-api-toc-item" href="#hook"><div class="vael-api-toc-name"><code>Hook</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#mocked"><div class="vael-api-toc-name"><code>Mocked</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#teststreamtransform"><div class="vael-api-toc-name"><code>TestStreamTransform</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Transform accepted by <code>TestsStream.compose()</code>: a generator/reporter function receiving the source stream as an async iterable, or a Duple...</div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Constants (14)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#snapshot-1"><div class="vael-api-toc-name"><code>snapshot</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#skip"><div class="vael-api-toc-name"><code>skip</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Register a test that is skipped unless its condition holds (Node parity sugar for <code>test.skip</code>).</div></a>
<a class="vael-api-toc-item" href="#todo"><div class="vael-api-toc-name"><code>todo</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Register a todo test (sugar for <code>test.todo</code>).</div></a>
<a class="vael-api-toc-item" href="#only"><div class="vael-api-toc-name"><code>only</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Register an only-filtered test (sugar for <code>test.only</code>).</div></a>
<a class="vael-api-toc-item" href="#assert"><div class="vael-api-toc-name"><code>assert</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">The strict assert module used as <code>context.assert</code>.</div></a>
<a class="vael-api-toc-item" href="#test"><div class="vael-api-toc-name"><code>test</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#it"><div class="vael-api-toc-name"><code>it</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#describe"><div class="vael-api-toc-name"><code>describe</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Register a suite and collect its children synchronously.</div></a>
<a class="vael-api-toc-item" href="#suite"><div class="vael-api-toc-name"><code>suite</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#before"><div class="vael-api-toc-name"><code>before</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#after"><div class="vael-api-toc-name"><code>after</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#beforeeach"><div class="vael-api-toc-name"><code>beforeEach</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#aftereach"><div class="vael-api-toc-name"><code>afterEach</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#mock"><div class="vael-api-toc-name"><code>mock</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc"></div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Default Export (1)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#default-export-1"><div class="vael-api-toc-name"><code>default export</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></span></div><div class="vael-api-toc-desc">Default export of <code>node:test</code>.</div></a>
</div></div>
</div>

## Functions

### run

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> run(options?: <a class="vael-type-link" href="#runoptions">RunOptions</a>): <a class="vael-type-link" href="#testsstream">TestsStream</a>;</code></pre>

Programmatic runner. Returns an async iterable of `TestEvent`s (or
reporter output chunks when `reporter` is given). With no `files`, it
drains tests registered on the root; summary diagnostics
(`tests/suites/pass/fail/cancelled/skipped/todo/duration_ms`) and a
`test:summary` event are emitted at the end.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#runoptions">RunOptions</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#testsstream">TestsStream</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { run } from "node:test";
for await (const event of run({ files: [] })) {
console.log(event.type);
}
```

### getTestContext

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> getTestContext(): <a class="vael-type-link" href="#testcontext">TestContext</a> | <a class="vael-type-link" href="#suitecontext">SuiteContext</a> | <span class="vael-tok-kw">undefined</span>;</code></pre>

Return the context of the currently running test/suite, if any.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#testcontext">TestContext</a> | <a class="vael-type-link" href="#suitecontext">SuiteContext</a> | <span class="vael-tok-kw">undefined</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test, { getTestContext } from "node:test";
test("ctx", () => {
  console.log(getTestContext()?.name);
});
```

### expectFailure

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">function</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> expectFailure(name: <span class="vael-tok-kw">string</span>, options?: <a class="vael-type-link" href="#testoptions">TestOptions</a>, fn?: <a class="vael-type-link" href="#testfn">TestFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;
<span class="vael-tok-kw">export</span> <span class="vael-tok-kw">function</span> expectFailure(name: <span class="vael-tok-kw">string</span>, fn: <a class="vael-type-link" href="#testfn">TestFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;</code></pre>

Register a test expected to fail.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Overload 1 — <code>expectFailure(name, options?, fn?)</code></div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testoptions">TestOptions</a></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testfn">TestFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;</code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Overload 2 — <code>expectFailure(name, fn)</code></div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testfn">TestFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Examples</div>

```ts
import { expectFailure } from "node:test";
expectFailure("known failure", () => {
  throw new Error("expected");
});
```

```ts
import { expectFailure } from "node:test";
expectFailure("known failure", () => {
  throw new Error("expected");
});
```

## Interfaces

### TestOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> TestOptions {
  skip?: <span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">string</span>;
  todo?: <span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">string</span>;
  only?: <span class="vael-tok-kw">boolean</span>;
  timeout?: <span class="vael-tok-kw">number</span>;
  concurrency?: <span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">number</span>;
  signal?: AbortSignal;
  plan?: <span class="vael-tok-kw">number</span>;
  expectFailure?: <span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">string</span> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp" target="_blank" rel="noopener">RegExp</a> | ((error: <span class="vael-tok-kw">unknown</span>) =&gt; <span class="vael-tok-kw">boolean</span>);
  tags?: <span class="vael-tok-kw">string</span>[];
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>skip</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>todo</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>only</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>timeout</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Deadline in milliseconds. There is no default timeout. <code>Infinity</code> disables the timer; <code>0</code> schedules a 0ms timer. Finite timeouts need timers (timer-less builds throw <code>ERR_NOT_IMPLEMENTED</code> when one is set).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>concurrency</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>signal</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">AbortSignal</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>plan</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Expected assertion+subtest count; checked at test end.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>expectFailure</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">string</span> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp" target="_blank" rel="noopener">RegExp</a> | ((error: <span class="vael-tok-kw">unknown</span>) =&gt; <span class="vael-tok-kw">boolean</span>)</code></td><td>Expect this test to fail: <code>true</code> accepts any failure, a string or <code>RegExp</code> is matched against the failure message, and a function is called with the failure reason.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>tags</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span>[]</code></td><td>Tags attached to the test (also exposed as <code>context.tags</code>).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

### TestContext

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> TestContext <span class="vael-tok-kw">extends</span> <a class="vael-type-link" href="#testcontextextras">TestContextExtras</a> {
  <span class="vael-tok-kw">readonly</span> name: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> signal: AbortSignal;
  <span class="vael-tok-kw">readonly</span> assert: <span class="vael-tok-kw">typeof</span> import(<span class="vael-tok-str">&quot;node:assert/strict&quot;</span>).<span class="vael-tok-kw">default</span> &amp; {
      <span class="vael-tok-cmt">/** Assert `value` matches the stored snapshot for this test. */</span>
      snapshot(value: <span class="vael-tok-kw">unknown</span>, message?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
      <span class="vael-tok-cmt">/** Assert the contents of the file at `path` match the stored snapshot. */</span>
      fileSnapshot(path: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
    };
  <span class="vael-tok-kw">readonly</span> mock: <a class="vael-type-link" href="#mocktracker">MockTracker</a>;
  test: <a class="vael-type-link" href="#testregistration">TestRegistration</a>;
  skip(message?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
  todo(message?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
  diagnostic(message: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
  plan(count: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;
  before: <a class="vael-type-link" href="#hook">Hook</a>;
  after: <a class="vael-type-link" href="#hook">Hook</a>;
  beforeEach: <a class="vael-type-link" href="#hook">Hook</a>;
  afterEach: <a class="vael-type-link" href="#hook">Hook</a>;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>name</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>signal</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline">AbortSignal</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>assert</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">typeof</span> import(<span class="vael-tok-str">&quot;node:assert/strict&quot;</span>).<span class="vael-tok-kw">default</span> &amp; {
      <span class="vael-tok-cmt">/** Assert `value` matches the stored snapshot for this test. */</span>
      snapshot(value: <span class="vael-tok-kw">unknown</span>, message?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
      <span class="vael-tok-cmt">/** Assert the contents of the file at `path` match the stored snapshot. */</span>
      fileSnapshot(path: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
    }</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>mock</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#mocktracker">MockTracker</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>test</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testregistration">TestRegistration</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>before</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#hook">Hook</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>after</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#hook">Hook</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>beforeEach</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#hook">Hook</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>afterEach</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#hook">Hook</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### TestContext.skip

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>skip(message?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>message</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("optional", (t) => { t.skip("fixture unavailable"); });
```

#### TestContext.todo

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>todo(message?: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>message</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("pending case", (t) => { t.todo("not implemented"); });
```

#### TestContext.diagnostic

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>diagnostic(message: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>message</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("trace", (t) => t.diagnostic("finished setup"));
```

#### TestContext.plan

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>plan(count: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Checks the number of calls through `t.assert` plus completed subtests when this test finishes.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>count</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("counted assertion", (t) => { t.plan(1); t.assert.ok(true); });
```

### TestContextExtras

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> TestContextExtras {
  runOnly(only?: <span class="vael-tok-kw">boolean</span>): <span class="vael-tok-kw">void</span>;
  log(...args: <span class="vael-tok-kw">unknown</span>[]): <span class="vael-tok-kw">void</span>;
  <span class="vael-tok-kw">readonly</span> error: <span class="vael-tok-kw">unknown</span>;
  <span class="vael-tok-kw">readonly</span> passed: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> attempt: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> tags: <span class="vael-tok-kw">string</span>[];
  <span class="vael-tok-kw">readonly</span> workerId: <span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span>;
  <span class="vael-tok-kw">readonly</span> fullName: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> filePath: <span class="vael-tok-kw">string</span>;
  waitFor(promise: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">unknown</span>&gt;): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>error</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></td><td>Failure reason once the test has failed, otherwise <code>null</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>passed</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether the test has passed.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>attempt</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Retry attempt number (retries are not performed; always <code>0</code>).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>tags</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span>[]</code></td><td>Tags declared via <code>options.tags</code>.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>workerId</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span> | <span class="vael-tok-kw">undefined</span></code></td><td>Worker id when running under a worker harness (otherwise <code>undefined</code>).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>fullName</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Slash-joined full test path.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>filePath</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Path of the file that registered the test, when known.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### TestContextExtras.runOnly

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>runOnly(only?: <span class="vael-tok-kw">boolean</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Mark this test as `only` for its parent's remaining subtests.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>only</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("only this", (t) => {
  t.runOnly();
});
```

#### TestContextExtras.log

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>log(...args: <span class="vael-tok-kw">unknown</span>[]): <span class="vael-tok-kw">void</span>;</code></pre>

Emit a structured log event for the current test.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>...args</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span>[]</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("logged", (t) => {
  t.log("details", { step: 1 });
});
```

#### TestContextExtras.waitFor

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>waitFor(promise: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">unknown</span>&gt;): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;</code></pre>

Wait for `promise` to settle before continuing.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>promise</code></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">unknown</span>&gt;</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("waits", async (t) => {
  await t.waitFor(Promise.resolve());
});
```

### RegisterTest

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> RegisterTest&lt;Result = <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;&gt; {
  (name: <span class="vael-tok-kw">string</span>, options?: <a class="vael-type-link" href="#testoptions">TestOptions</a>, fn?: <a class="vael-type-link" href="#testfn">TestFn</a>): Result;
  (name: <span class="vael-tok-kw">string</span>, fn: <a class="vael-type-link" href="#testfn">TestFn</a>): Result;
  (fn: <a class="vael-type-link" href="#testfn">TestFn</a>): Result;
  (options: <a class="vael-type-link" href="#testoptions">TestOptions</a>, fn: <a class="vael-type-link" href="#testfn">TestFn</a>): Result;
}</code></pre>

<div class="vael-api-sublabel">Call Signature</div>
<pre class="vael-sig"><code>(name: <span class="vael-tok-kw">string</span>, options?: <a class="vael-type-link" href="#testoptions">TestOptions</a>, fn?: <a class="vael-type-link" href="#testfn">TestFn</a>): Result;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testoptions">TestOptions</a></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testfn">TestFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">Result</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("bounded", { timeout: 100 }, (t) => t.assert.ok(true));
```

<div class="vael-api-sublabel">Call Signature</div>
<pre class="vael-sig"><code>(name: <span class="vael-tok-kw">string</span>, fn: <a class="vael-type-link" href="#testfn">TestFn</a>): Result;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testfn">TestFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">Result</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("named", (t) => t.assert.ok(true));
```

<div class="vael-api-sublabel">Call Signature</div>
<pre class="vael-sig"><code>(fn: <a class="vael-type-link" href="#testfn">TestFn</a>): Result;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>fn</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testfn">TestFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">Result</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test(function named(t) { t.assert.ok(true); });
```

<div class="vael-api-sublabel">Call Signature</div>
<pre class="vael-sig"><code>(options: <a class="vael-type-link" href="#testoptions">TestOptions</a>, fn: <a class="vael-type-link" href="#testfn">TestFn</a>): Result;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>options</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testoptions">TestOptions</a></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testfn">TestFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">Result</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test({ timeout: 100 }, (t) => t.assert.ok(true));
```

### TestRegistration

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> TestRegistration&lt;Result = <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;&gt; <span class="vael-tok-kw">extends</span> <a class="vael-type-link" href="#registertest">RegisterTest</a>&lt;Result&gt; {
  skip: <a class="vael-type-link" href="#registertest">RegisterTest</a>&lt;Result&gt;;
  todo: <a class="vael-type-link" href="#registertest">RegisterTest</a>&lt;Result&gt;;
  only: <a class="vael-type-link" href="#registertest">RegisterTest</a>&lt;Result&gt;;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>skip</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#registertest">RegisterTest</a>&lt;Result&gt;</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>todo</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#registertest">RegisterTest</a>&lt;Result&gt;</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>only</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#registertest">RegisterTest</a>&lt;Result&gt;</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

### SuiteContext

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> SuiteContext {
  <span class="vael-tok-kw">readonly</span> name: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> signal: AbortSignal;
  <span class="vael-tok-kw">readonly</span> filePath: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> fullName: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> passed: <span class="vael-tok-kw">boolean</span>;
  <span class="vael-tok-kw">readonly</span> attempt: <span class="vael-tok-kw">number</span>;
  diagnostic(message: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
  log(...args: <span class="vael-tok-kw">unknown</span>[]): <span class="vael-tok-kw">void</span>;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>name</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>signal</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline">AbortSignal</code></td><td>Abort signal for the suite (aborted when the suite finishes).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>filePath</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Path of the file that registered the suite, when known.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>fullName</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td>Slash-joined full suite path.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>passed</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td>Whether the suite has passed.</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>attempt</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td>Retry attempt number (always <code>0</code>).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### SuiteContext.diagnostic

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>diagnostic(message: <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>message</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { describe } from "node:test";
describe("suite", (ctx) => {
  ctx.diagnostic("suite ready");
});
```

#### SuiteContext.log

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>log(...args: <span class="vael-tok-kw">unknown</span>[]): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>...args</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span>[]</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { describe } from "node:test";
describe("suite", (ctx) => {
  ctx.log("suite details");
});
```

### RegisterSuite

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> RegisterSuite {
  (name: <span class="vael-tok-kw">string</span>, options?: <a class="vael-type-link" href="#testoptions">TestOptions</a>, fn?: <a class="vael-type-link" href="#suitefn">SuiteFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;
  (name: <span class="vael-tok-kw">string</span>, fn: <a class="vael-type-link" href="#suitefn">SuiteFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;
  (fn: <a class="vael-type-link" href="#suitefn">SuiteFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;
  (options: <a class="vael-type-link" href="#testoptions">TestOptions</a>, fn: <a class="vael-type-link" href="#suitefn">SuiteFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;
}</code></pre>

<div class="vael-api-sublabel">Call Signature</div>
<pre class="vael-sig"><code>(name: <span class="vael-tok-kw">string</span>, options?: <a class="vael-type-link" href="#testoptions">TestOptions</a>, fn?: <a class="vael-type-link" href="#suitefn">SuiteFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testoptions">TestOptions</a></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#suitefn">SuiteFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { describe } from "node:test";
describe("optional", { skip: true }, () => {});
```

<div class="vael-api-sublabel">Call Signature</div>
<pre class="vael-sig"><code>(name: <span class="vael-tok-kw">string</span>, fn: <a class="vael-type-link" href="#suitefn">SuiteFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>name</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#suitefn">SuiteFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test, { describe } from "node:test";
describe("parser", () => { test("accepts text", (t) => t.assert.ok(true)); });
```

<div class="vael-api-sublabel">Call Signature</div>
<pre class="vael-sig"><code>(fn: <a class="vael-type-link" href="#suitefn">SuiteFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>fn</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#suitefn">SuiteFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { suite } from "node:test";
suite(function parser() {});
```

<div class="vael-api-sublabel">Call Signature</div>
<pre class="vael-sig"><code>(options: <a class="vael-type-link" href="#testoptions">TestOptions</a>, fn: <a class="vael-type-link" href="#suitefn">SuiteFn</a>): <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>options</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#testoptions">TestOptions</a></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#suitefn">SuiteFn</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { suite } from "node:test";
suite({ timeout: 100 }, function parser() {});
```

### SuiteRegistration

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> SuiteRegistration <span class="vael-tok-kw">extends</span> <a class="vael-type-link" href="#registersuite">RegisterSuite</a> {
  skip: <a class="vael-type-link" href="#registersuite">RegisterSuite</a>;
  todo: <a class="vael-type-link" href="#registersuite">RegisterSuite</a>;
  only: <a class="vael-type-link" href="#registersuite">RegisterSuite</a>;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>skip</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#registersuite">RegisterSuite</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>todo</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#registersuite">RegisterSuite</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>only</code> </td><td><code class="vael-type-inline"><a class="vael-type-link" href="#registersuite">RegisterSuite</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

### MockCall

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> MockCall&lt;F <span class="vael-tok-kw">extends</span> (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt; {
  arguments: Parameters&lt;F&gt;;
  <span class="vael-tok-kw">this</span>: <span class="vael-tok-kw">unknown</span>;
  target: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function" target="_blank" rel="noopener">Function</a> | <span class="vael-tok-kw">undefined</span>;
  result: ReturnType&lt;F&gt; | <span class="vael-tok-kw">undefined</span>;
  error: <span class="vael-tok-kw">unknown</span>;
  stack: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a>;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>arguments</code> </td><td><code class="vael-type-inline">Parameters&lt;F&gt;</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>this</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>target</code> </td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function" target="_blank" rel="noopener">Function</a> | <span class="vael-tok-kw">undefined</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>result</code> </td><td><code class="vael-type-inline">ReturnType&lt;F&gt; | <span class="vael-tok-kw">undefined</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>error</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>stack</code> </td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error" target="_blank" rel="noopener">Error</a></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

### MockContext

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> MockContext&lt;F <span class="vael-tok-kw">extends</span> (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt; {
  <span class="vael-tok-kw">readonly</span> calls: <a class="vael-type-link" href="#mockcall">MockCall</a>&lt;F&gt;[];
  callCount(): <span class="vael-tok-kw">number</span>;
  mockImplementation(fn: F): <span class="vael-tok-kw">void</span>;
  mockImplementationOnce(fn: F, index?: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;
  resetCalls(): <span class="vael-tok-kw">void</span>;
  mockReturnValue(value: ReturnType&lt;F&gt;): <span class="vael-tok-kw">void</span>;
  mockResolvedValue(value: Awaited&lt;ReturnType&lt;F&gt;&gt;): <span class="vael-tok-kw">void</span>;
  mockRejectedValue(reason: <span class="vael-tok-kw">unknown</span>): <span class="vael-tok-kw">void</span>;
  mockThrownValue(reason: <span class="vael-tok-kw">unknown</span>): <span class="vael-tok-kw">void</span>;
  restore(): <span class="vael-tok-kw">void</span>;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>calls</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#mockcall">MockCall</a>&lt;F&gt;[]</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### MockContext.callCount

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>callCount(): <span class="vael-tok-kw">number</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const fn = mock.fn(() => 1);
fn();
console.log(fn.mock.callCount());
```

#### MockContext.mockImplementation

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>mockImplementation(fn: F): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>fn</code></td><td><code class="vael-type-inline">F</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const fn = mock.fn(() => 1);
fn.mock.mockImplementation(() => 2);
```

#### MockContext.mockImplementationOnce

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>mockImplementationOnce(fn: F, index?: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>fn</code></td><td><code class="vael-type-inline">F</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>index</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const fn = mock.fn(() => 1);
fn.mock.mockImplementationOnce(() => 2);
```

#### MockContext.resetCalls

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>resetCalls(): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const fn = mock.fn(() => 1);
fn();
fn.mock.resetCalls();
```

#### MockContext.mockReturnValue

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>mockReturnValue(value: ReturnType&lt;F&gt;): <span class="vael-tok-kw">void</span>;</code></pre>

Make the mock return `value` on subsequent calls.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>value</code></td><td><code class="vael-type-inline">ReturnType&lt;F&gt;</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const fn = mock.fn(() => 1);
fn.mock.mockReturnValue(7);
console.log(fn());
```

#### MockContext.mockResolvedValue

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>mockResolvedValue(value: Awaited&lt;ReturnType&lt;F&gt;&gt;): <span class="vael-tok-kw">void</span>;</code></pre>

Make the mock return a promise resolving to `value`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>value</code></td><td><code class="vael-type-inline">Awaited&lt;ReturnType&lt;F&gt;&gt;</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const fn = mock.fn(async () => 1);
fn.mock.mockResolvedValue(7);
console.log(await fn());
```

#### MockContext.mockRejectedValue

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>mockRejectedValue(reason: <span class="vael-tok-kw">unknown</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Make the mock return a promise rejecting with `reason`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>reason</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const fn = mock.fn(async () => 1);
fn.mock.mockRejectedValue(new Error("nope"));
await fn().catch((e) => console.log(e.message));
```

#### MockContext.mockThrownValue

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>mockThrownValue(reason: <span class="vael-tok-kw">unknown</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Make the mock throw `reason` on subsequent calls.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>reason</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const fn = mock.fn(() => 1);
fn.mock.mockThrownValue(new Error("boom"));
try { fn(); } catch { console.log("threw"); }
```

#### MockContext.restore

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>restore(): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const service = { value: () => 1 };
mock.method(service, "value", () => 2).mock.restore();
```

### MockFunctionOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> MockFunctionOptions {
  times?: <span class="vael-tok-kw">number</span>;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>times</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

### MockMethodOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> MockMethodOptions <span class="vael-tok-kw">extends</span> <a class="vael-type-link" href="#mockfunctionoptions">MockFunctionOptions</a> {
  getter?: <span class="vael-tok-kw">boolean</span>;
  setter?: <span class="vael-tok-kw">boolean</span>;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>getter</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>setter</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

### MockTimers

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> MockTimers {
  enable(options?: { apis?: <span class="vael-tok-kw">string</span>[] }): <span class="vael-tok-kw">void</span>;
  tick(milliseconds: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;
  setTime(milliseconds: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;
  runAll(): <span class="vael-tok-kw">void</span>;
  reset(): <span class="vael-tok-kw">void</span>;
}</code></pre>

Fake-timers controller exposed as `mock.timers`.

<div class="vael-api-sublabel">Methods</div>

#### MockTimers.enable

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>enable(options?: { apis?: <span class="vael-tok-kw">string</span>[] }): <span class="vael-tok-kw">void</span>;</code></pre>

Replace the selected globals with fake timers.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">{ apis?: <span class="vael-tok-kw">string</span>[] }</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
mock.timers.enable({ apis: ["setTimeout"] });
setTimeout(() => console.log("fake"), 100);
mock.timers.tick(100);
mock.timers.reset();
```

#### MockTimers.tick

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>tick(milliseconds: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Advance the fake clock by `ms`, firing due timers in order.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>milliseconds</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
mock.timers.enable({ apis: ["setTimeout"] });
let fired = false;
setTimeout(() => { fired = true; }, 50);
mock.timers.tick(50);
console.log(fired);
mock.timers.reset();
```

#### MockTimers.setTime

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>setTime(milliseconds: <span class="vael-tok-kw">number</span>): <span class="vael-tok-kw">void</span>;</code></pre>

Set the fake clock to an absolute epoch-milliseconds time.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>milliseconds</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
mock.timers.enable({ apis: ["Date"] });
mock.timers.setTime(1700000000000);
console.log(Date.now());
mock.timers.reset();
```

#### MockTimers.runAll

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>runAll(): <span class="vael-tok-kw">void</span>;</code></pre>

Fire every pending timer (bounded).

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
mock.timers.enable({ apis: ["setTimeout"] });
setTimeout(() => console.log("ran"), 10);
mock.timers.runAll();
mock.timers.reset();
```

#### MockTimers.reset

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>reset(): <span class="vael-tok-kw">void</span>;</code></pre>

Restore the real globals and drop pending fake timers.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
mock.timers.enable({ apis: ["setTimeout"] });
mock.timers.reset();
console.log(typeof setTimeout);
```

### MockTracker

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> MockTracker {
  <span class="vael-tok-kw">readonly</span> timers: <a class="vael-type-link" href="#mocktimers">MockTimers</a>;
  fn&lt;F <span class="vael-tok-kw">extends</span> (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;(original?: F, implementation?: F, options?: <a class="vael-type-link" href="#mockfunctionoptions">MockFunctionOptions</a>): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;F&gt;;
  fn(options: <a class="vael-type-link" href="#mockfunctionoptions">MockFunctionOptions</a>): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;;
  method&lt;T <span class="vael-tok-kw">extends</span> object, K <span class="vael-tok-kw">extends</span> <span class="vael-tok-kw">keyof</span> T, F <span class="vael-tok-kw">extends</span> Extract&lt;T[K], (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;&gt;(
      object: T, key: K, implementation?: F, options?: <a class="vael-type-link" href="#mockmethodoptions">MockMethodOptions</a>,
    ): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;F&gt;;
  getter&lt;T <span class="vael-tok-kw">extends</span> object, K <span class="vael-tok-kw">extends</span> <span class="vael-tok-kw">keyof</span> T&gt;(object: T, key: K, fn?: () =&gt; T[K]): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;() =&gt; T[K]&gt;;
  setter&lt;T <span class="vael-tok-kw">extends</span> object, K <span class="vael-tok-kw">extends</span> <span class="vael-tok-kw">keyof</span> T&gt;(object: T, key: K, fn?: (value: T[K]) =&gt; <span class="vael-tok-kw">void</span>): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;(value: T[K]) =&gt; <span class="vael-tok-kw">void</span>&gt;;
  property&lt;T <span class="vael-tok-kw">extends</span> object, K <span class="vael-tok-kw">extends</span> <span class="vael-tok-kw">keyof</span> T&gt;(
      object: T,
      key: K,
      value: T[K] | PropertyDescriptor,
      options?: { enumerable?: <span class="vael-tok-kw">boolean</span>; writable?: <span class="vael-tok-kw">boolean</span> },
    ): T;
  restoreAll(): <span class="vael-tok-kw">void</span>;
  reset(): <span class="vael-tok-kw">void</span>;
}</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>timers</code> <span class="vael-pill vael-pill-opt">readonly</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#mocktimers">MockTimers</a></code></td><td>Fake-timers controller (replaces globals such as <code>setTimeout</code>).</td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

<div class="vael-api-sublabel">Methods</div>

#### MockTracker.fn

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>fn&lt;F <span class="vael-tok-kw">extends</span> (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;(original?: F, implementation?: F, options?: <a class="vael-type-link" href="#mockfunctionoptions">MockFunctionOptions</a>): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;F&gt;;
fn(options: <a class="vael-type-link" href="#mockfunctionoptions">MockFunctionOptions</a>): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Overload 1 — <code>fn(original?, implementation?, options?)</code></div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>original</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">F</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>implementation</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">F</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#mockfunctionoptions">MockFunctionOptions</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#mocked">Mocked</a>&lt;F&gt;</code></div></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Overload 2 — <code>fn(options)</code></div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>options</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#mockfunctionoptions">MockFunctionOptions</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#mocked">Mocked</a>&lt;(...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const fn = mock.fn(() => 1);
console.log(fn());
```

#### MockTracker.method

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>method&lt;T <span class="vael-tok-kw">extends</span> object, K <span class="vael-tok-kw">extends</span> <span class="vael-tok-kw">keyof</span> T, F <span class="vael-tok-kw">extends</span> Extract&lt;T[K], (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt;&gt;(
  object: T, key: K, implementation?: F, options?: <a class="vael-type-link" href="#mockmethodoptions">MockMethodOptions</a>,
): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;F&gt;;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>object</code></td><td><code class="vael-type-inline">T</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>key</code></td><td><code class="vael-type-inline">K</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>implementation</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">F</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#mockmethodoptions">MockMethodOptions</a></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#mocked">Mocked</a>&lt;F&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("mock method", (t) => {
 const service = { value: () => 1 };
 t.mock.method(service, "value", () => 2);
 t.assert.equal(service.value(), 2);
});
```

#### MockTracker.getter

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>getter&lt;T <span class="vael-tok-kw">extends</span> object, K <span class="vael-tok-kw">extends</span> <span class="vael-tok-kw">keyof</span> T&gt;(object: T, key: K, fn?: () =&gt; T[K]): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;() =&gt; T[K]&gt;;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>object</code></td><td><code class="vael-type-inline">T</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>key</code></td><td><code class="vael-type-inline">K</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">() =&gt; T[K]</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#mocked">Mocked</a>&lt;() =&gt; T[K]&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("mock getter", (t) => {
 const service = { get value() { return 1; } };
 t.mock.getter(service, "value", () => 2);
 t.assert.equal(service.value, 2);
});
```

#### MockTracker.setter

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>setter&lt;T <span class="vael-tok-kw">extends</span> object, K <span class="vael-tok-kw">extends</span> <span class="vael-tok-kw">keyof</span> T&gt;(object: T, key: K, fn?: (value: T[K]) =&gt; <span class="vael-tok-kw">void</span>): <a class="vael-type-link" href="#mocked">Mocked</a>&lt;(value: T[K]) =&gt; <span class="vael-tok-kw">void</span>&gt;;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>object</code></td><td><code class="vael-type-inline">T</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>key</code></td><td><code class="vael-type-inline">K</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>fn</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">(value: T[K]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#mocked">Mocked</a>&lt;(value: T[K]) =&gt; <span class="vael-tok-kw">void</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import test from "node:test";
test("record assignment", (t) => {
 const service = { set value(_value: number) {} };
 const setter = t.mock.setter(service, "value");
 service.value = 2;
 t.assert.equal(setter.mock.callCount(), 1);
});
```

#### MockTracker.property

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>property&lt;T <span class="vael-tok-kw">extends</span> object, K <span class="vael-tok-kw">extends</span> <span class="vael-tok-kw">keyof</span> T&gt;(
  object: T,
  key: K,
  value: T[K] | PropertyDescriptor,
  options?: { enumerable?: <span class="vael-tok-kw">boolean</span>; writable?: <span class="vael-tok-kw">boolean</span> },
): T;</code></pre>

Replace a data (or accessor-descriptor) property with a new value.
Restored by `restoreAll()` / `reset()`. Returns the target object,
mirroring Node.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>object</code></td><td><code class="vael-type-inline">T</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>key</code></td><td><code class="vael-type-inline">K</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>value</code></td><td><code class="vael-type-inline">T[K] | PropertyDescriptor</code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>options</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">{ enumerable?: <span class="vael-tok-kw">boolean</span>; writable?: <span class="vael-tok-kw">boolean</span> }</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">T</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const config = { retries: 1 };
mock.property(config, "retries", 5);
console.log(config.retries);
mock.restoreAll();
```

#### MockTracker.restoreAll

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>restoreAll(): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
const service = { value: () => 1 };
mock.method(service, "value", () => 2);
mock.restoreAll();
```

#### MockTracker.reset

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>reset(): <span class="vael-tok-kw">void</span>;</code></pre>

Restore implementations and stop tracking the existing mocks.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { mock } from "node:test";
mock.fn(() => 1);
mock.reset();
```

### Snapshot

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> Snapshot {
  setDefaultSnapshotSerializers(serializers: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array" target="_blank" rel="noopener">Array</a>&lt;(value: <span class="vael-tok-kw">unknown</span>) =&gt; <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;): <span class="vael-tok-kw">void</span>;
  setResolveSnapshotPath(fn: (testPath: <span class="vael-tok-kw">string</span>, key: <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;
}</code></pre>

Snapshot configuration object exposed as the `snapshot` export.

<div class="vael-api-sublabel">Methods</div>

#### Snapshot.setDefaultSnapshotSerializers

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>setDefaultSnapshotSerializers(serializers: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array" target="_blank" rel="noopener">Array</a>&lt;(value: <span class="vael-tok-kw">unknown</span>) =&gt; <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>serializers</code></td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array" target="_blank" rel="noopener">Array</a>&lt;(value: <span class="vael-tok-kw">unknown</span>) =&gt; <span class="vael-tok-kw">string</span> | <span class="vael-tok-kw">undefined</span>&gt;</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { snapshot } from "node:test";
snapshot.setDefaultSnapshotSerializers([() => "custom"]);
```

#### Snapshot.setResolveSnapshotPath

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>setResolveSnapshotPath(fn: (testPath: <span class="vael-tok-kw">string</span>, key: <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">string</span>): <span class="vael-tok-kw">void</span>;</code></pre>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>fn</code></td><td><code class="vael-type-inline">(testPath: <span class="vael-tok-kw">string</span>, key: <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">void</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { snapshot } from "node:test";
snapshot.setResolveSnapshotPath((testPath) => testPath + ".snapshots.json");
```

### RunOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> RunOptions {
  files?: <span class="vael-tok-kw">string</span>[];
  reporter?: <span class="vael-tok-kw">string</span> | ((source: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols" target="_blank" rel="noopener">AsyncIterable</a>&lt;<a class="vael-type-link" href="#testevent">TestEvent</a>&gt;) =&gt; <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols" target="_blank" rel="noopener">AsyncIterable</a>&lt;<span class="vael-tok-kw">string</span>&gt;);
  signal?: AbortSignal;
  timeout?: <span class="vael-tok-kw">number</span>;
  concurrency?: <span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">number</span>;
}</code></pre>

Options accepted by `run()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>files</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span>[]</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>reporter</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span> | ((source: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols" target="_blank" rel="noopener">AsyncIterable</a>&lt;<a class="vael-type-link" href="#testevent">TestEvent</a>&gt;) =&gt; <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols" target="_blank" rel="noopener">AsyncIterable</a>&lt;<span class="vael-tok-kw">string</span>&gt;)</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>signal</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline">AbortSignal</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>timeout</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>concurrency</code> <span class="vael-pill vael-pill-opt">optional</span></td><td><code class="vael-type-inline"><span class="vael-tok-kw">boolean</span> | <span class="vael-tok-kw">number</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

### TestEvent

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> TestEvent {
  <span class="vael-tok-kw">type</span>: <span class="vael-tok-kw">string</span>;
  data: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">unknown</span>&gt;;
}</code></pre>

Event emitted by the standalone runner / `run()` stream.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Properties</div><table class="vael-api-table"><thead><tr><th>Property</th><th>Type</th><th>Description</th><th>Since</th></tr></thead><tbody><tr><td><code>type</code> </td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr><tr><td><code>data</code> </td><td><code class="vael-type-inline"><a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type" target="_blank" rel="noopener">Record</a>&lt;<span class="vael-tok-kw">string</span>, <span class="vael-tok-kw">unknown</span>&gt;</code></td><td><span class="vael-muted">—</span></td><td><span class="vael-pill vael-pill-since">v0.0.0-alpha.16</span></td></tr></tbody></table></div>

### TestsStream

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">interface</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">interface</span> TestsStream <span class="vael-tok-kw">extends</span> <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols" target="_blank" rel="noopener">AsyncIterable</a>&lt;<a class="vael-type-link" href="#testevent">TestEvent</a> | <span class="vael-tok-kw">string</span>&gt; {
  on(event: <span class="vael-tok-str">&quot;data&quot;</span>, listener: (chunk: <a class="vael-type-link" href="#testevent">TestEvent</a> | <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  on(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  addListener(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  once(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  removeListener(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  off(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
  resume(): <span class="vael-tok-kw">this</span>;
  pause(): <span class="vael-tok-kw">this</span>;
  pipe(dest: { write(chunk: <span class="vael-tok-kw">never</span>): <span class="vael-tok-kw">unknown</span>; end?: () =&gt; <span class="vael-tok-kw">void</span> }): <span class="vael-tok-kw">unknown</span>;
  compose(...transforms: <a class="vael-type-link" href="#teststreamtransform">TestStreamTransform</a>[]): <a class="vael-type-link" href="#testsstream">TestsStream</a>;
  [Symbol.asyncIterator](): AsyncIterator&lt;<a class="vael-type-link" href="#testevent">TestEvent</a> | <span class="vael-tok-kw">string</span>&gt;;
}</code></pre>

Stream returned by `run()` (and by `TestsStream.compose()`): an
async iterable of test events (or reporter chunks) with EventEmitter-
style subscription and Node-compatible `compose()` piping. All
internal state is private; no `_`-prefixed properties are exposed.

<div class="vael-api-sublabel">Methods</div>

#### TestsStream.on

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>on(event: <span class="vael-tok-str">&quot;data&quot;</span>, listener: (chunk: <a class="vael-type-link" href="#testevent">TestEvent</a> | <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;
on(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Subscribe to `data`, `end`, `error`, or named test events.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>event</code></td><td><code class="vael-type-inline"><span class="vael-tok-str">&quot;data&quot;</span> | <span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(chunk: <a class="vael-type-link" href="#testevent">TestEvent</a> | <span class="vael-tok-kw">string</span>) =&gt; <span class="vael-tok-kw">void</span> | (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Examples</div>

```ts
const falls = run({ files: [] });
falls.on("data", (event) => console.log(event.type));
```

```ts
const falls = run({ files: [] });
falls.on("end", () => console.log("done"));
```

#### TestsStream.addListener

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>addListener(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Alias for `on()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>event</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
const falls = run({ files: [] });
falls.addListener("end", () => console.log("done"));
```

#### TestsStream.once

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>once(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Subscribe for a single event delivery.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>event</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
const falls = run({ files: [] });
falls.once("end", () => console.log("done"));
```

#### TestsStream.removeListener

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>removeListener(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Remove a previously registered listener.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>event</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
const falls = run({ files: [] });
const handler = () => {};
falls.removeListener("data", handler);
```

#### TestsStream.off

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>off(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">this</span>;</code></pre>

Alias for `removeListener()`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>event</code></td><td><code class="vael-type-inline"><span class="vael-tok-kw">string</span></code></td><td><span class="vael-muted">—</span></td></tr><tr><td><code>listener</code></td><td><code class="vael-type-inline">(...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span></code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
const falls = run({ files: [] });
const handler = () => {};
falls.off("data", handler);
```

#### TestsStream.resume

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>resume(): <span class="vael-tok-kw">this</span>;</code></pre>

Start or resume flowing delivery.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
const falls = run({ files: [] });
falls.resume();
```

#### TestsStream.pause

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>pause(): <span class="vael-tok-kw">this</span>;</code></pre>

Pause flowing delivery.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">this</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
const falls = run({ files: [] });
falls.pause();
```

#### TestsStream.pipe

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>pipe(dest: { write(chunk: <span class="vael-tok-kw">never</span>): <span class="vael-tok-kw">unknown</span>; end?: () =&gt; <span class="vael-tok-kw">void</span> }): <span class="vael-tok-kw">unknown</span>;</code></pre>

Forward every event to a writable destination.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>dest</code></td><td><code class="vael-type-inline">{ write(chunk: <span class="vael-tok-kw">never</span>): <span class="vael-tok-kw">unknown</span>; end?: () =&gt; <span class="vael-tok-kw">void</span> }</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><span class="vael-tok-kw">unknown</span></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
const falls = run({ files: [] });
falls.pipe(process.stdout);
```

#### TestsStream.compose

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>compose(...transforms: <a class="vael-type-link" href="#teststreamtransform">TestStreamTransform</a>[]): <a class="vael-type-link" href="#testsstream">TestsStream</a>;</code></pre>

Pipe this stream through reporter/generator/Duplex transforms;
the returned stream emits `end` only after the transform finishes.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Parameters</div><table class="vael-api-table"><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td><code>...transforms</code></td><td><code class="vael-type-inline"><a class="vael-type-link" href="#teststreamtransform">TestStreamTransform</a>[]</code></td><td><span class="vael-muted">—</span></td></tr></tbody></table></div>

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline"><a class="vael-type-link" href="#testsstream">TestsStream</a></code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
import { tap } from "node:test/reporters";
const falls = run({ files: [] }).compose(tap);
for await (const chunk of falls) console.log(chunk);
```

#### TestsStream.[Symbol.asyncIterator]

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">method</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span></div>
<pre class="vael-sig"><code>[Symbol.asyncIterator](): AsyncIterator&lt;<a class="vael-type-link" href="#testevent">TestEvent</a> | <span class="vael-tok-kw">string</span>&gt;;</code></pre>

Iterate events with `for await`.

<div class="vael-api-subblock"><div class="vael-api-sublabel">Returns</div><div class="vael-api-return"><code class="vael-type-inline">AsyncIterator&lt;<a class="vael-type-link" href="#testevent">TestEvent</a> | <span class="vael-tok-kw">string</span>&gt;</code></div></div>

<div class="vael-api-sublabel">Example</div>

```ts
const falls = run({ files: [] });
for await (const event of falls) console.log(event.type);
```

## Type Aliases

### HookOptions

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">type</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">type</span> HookOptions = <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#picktype-keys" target="_blank" rel="noopener">Pick</a>&lt;<a class="vael-type-link" href="#testoptions">TestOptions</a>, <span class="vael-tok-str">&quot;timeout&quot;</span>&gt;;</code></pre>

### TestFn

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">type</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">type</span> TestFn = (context: <a class="vael-type-link" href="#testcontext">TestContext</a>, done: (error?: <span class="vael-tok-kw">unknown</span>) =&gt; <span class="vael-tok-kw">void</span>) =&gt; <span class="vael-tok-kw">unknown</span>;</code></pre>

### SuiteFn

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">type</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">type</span> SuiteFn = (context: <a class="vael-type-link" href="#suitecontext">SuiteContext</a>) =&gt; <span class="vael-tok-kw">void</span> | <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise" target="_blank" rel="noopener">Promise</a>&lt;<span class="vael-tok-kw">void</span>&gt;;</code></pre>

Suite callback. May be async: children registered after an `await`
belong to the suite on engines with async-context propagation
(QuickJS/Lite bare-`await` continuations are UP-QJS-09 limited).

### Hook

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">type</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">type</span> Hook = (fn: <a class="vael-type-link" href="#testfn">TestFn</a>, options?: <a class="vael-type-link" href="#hookoptions">HookOptions</a>) =&gt; <span class="vael-tok-kw">void</span>;</code></pre>

### Mocked

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">type</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">type</span> Mocked&lt;F <span class="vael-tok-kw">extends</span> (...args: <span class="vael-tok-kw">any</span>[]) =&gt; <span class="vael-tok-kw">any</span>&gt; = F &amp; { mock: <a class="vael-type-link" href="#mockcontext">MockContext</a>&lt;F&gt; };</code></pre>

### TestStreamTransform

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">type</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">type</span> TestStreamTransform =
  | ((source: <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols" target="_blank" rel="noopener">AsyncIterable</a>&lt;<a class="vael-type-link" href="#testevent">TestEvent</a> | <span class="vael-tok-kw">string</span>&gt;) =&gt; <a class="vael-type-link vael-type-ext" href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols" target="_blank" rel="noopener">AsyncIterable</a>&lt;<span class="vael-tok-kw">unknown</span>&gt;)
  | {
      write(chunk: <span class="vael-tok-kw">unknown</span>): <span class="vael-tok-kw">unknown</span>;
      end(): <span class="vael-tok-kw">void</span>;
      on?(event: <span class="vael-tok-kw">string</span>, listener: (...args: <span class="vael-tok-kw">never</span>[]) =&gt; <span class="vael-tok-kw">void</span>): <span class="vael-tok-kw">unknown</span>;
      [Symbol.asyncIterator]?: () =&gt; AsyncIterator&lt;<span class="vael-tok-kw">unknown</span>&gt;;
    };</code></pre>

Transform accepted by `TestsStream.compose()`: a generator/reporter
function receiving the source stream as an async iterable, or a
Duplex/Transform stream.

## Constants

### snapshot

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> snapshot: <a class="vael-type-link" href="#snapshot">Snapshot</a>;</code></pre>

### skip

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> skip: <a class="vael-type-link" href="#registertest">RegisterTest</a>;</code></pre>

Register a test that is skipped unless its condition holds (Node parity sugar for `test.skip`).

### todo

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> todo: <a class="vael-type-link" href="#registertest">RegisterTest</a>;</code></pre>

Register a todo test (sugar for `test.todo`).

### only

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> only: <a class="vael-type-link" href="#registertest">RegisterTest</a>;</code></pre>

Register an only-filtered test (sugar for `test.only`).

### assert

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> assert: <span class="vael-tok-kw">typeof</span> import(<span class="vael-tok-str">&quot;node:assert/strict&quot;</span>).<span class="vael-tok-kw">default</span>;</code></pre>

The strict assert module used as `context.assert`.

### test

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> test: <a class="vael-type-link" href="#testregistration">TestRegistration</a> &amp; {
  test: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#test">test</a>;
  it: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#it">it</a>;
  describe: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#describe">describe</a>;
  suite: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#suite">suite</a>;
  mock: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#mock">mock</a>;
  before: <a class="vael-type-link" href="#hook">Hook</a>;
  after: <a class="vael-type-link" href="#hook">Hook</a>;
  beforeEach: <a class="vael-type-link" href="#hook">Hook</a>;
  afterEach: <a class="vael-type-link" href="#hook">Hook</a>;
  run: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#run">run</a>;
  snapshot: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#snapshot-1">snapshot</a>;
  getTestContext: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#gettestcontext">getTestContext</a>;
  expectFailure: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#expectfailure">expectFailure</a>;
  assert: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#assert">assert</a>;
};</code></pre>

### it

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> it: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#test">test</a>;</code></pre>

### describe

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> describe: <a class="vael-type-link" href="#suiteregistration">SuiteRegistration</a>;</code></pre>

Register a suite and collect its children synchronously.

### suite

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> suite: <span class="vael-tok-kw">typeof</span> <a class="vael-type-link" href="#describe">describe</a>;</code></pre>

### before

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> before: <a class="vael-type-link" href="#hook">Hook</a>;</code></pre>

### after

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> after: <a class="vael-type-link" href="#hook">Hook</a>;</code></pre>

### beforeEach

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> beforeEach: <a class="vael-type-link" href="#hook">Hook</a>;</code></pre>

### afterEach

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> afterEach: <a class="vael-type-link" href="#hook">Hook</a>;</code></pre>

### mock

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> mock: <a class="vael-type-link" href="#mocktracker">MockTracker</a>;</code></pre>

## Default Export

### default export

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">default</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.16</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">default</span> test;</code></pre>

Default export of `node:test`.

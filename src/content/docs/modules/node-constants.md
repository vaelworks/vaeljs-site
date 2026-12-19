---
title: "node:constants"
description: "Node-compatible merged constants (`node:constants`)."
---

Node-compatible merged constants (`node:constants`).

Flattens `os.constants` (dlopen, errno, priority, signals), `fs.constants`,
and `crypto.constants` into one frozen object, matching Node's
`node:constants` merge. Values follow the host platform (Linux shown;
darwin/win32 use their platform encodings at runtime).

<div class="vael-api-header-card">
  <div class="vael-api-header-row">
    <span class="vael-api-spec"><code>import ... from "node:constants"</code></span>
    <div class="vael-api-pills"><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span> <span class="vael-pill vael-pill-v8">vjs (V8)</span> <span class="vael-pill vael-pill-lite">vjs-lite (QuickJS)</span></div>
  </div>
  <div class="vael-api-feature"><strong>Cargo feature:</strong> <code>node-compat</code> (enabled by default; disable with <code>--no-node-compat</code>)</div>
  <div class="vael-api-note">Flattens <code>os.constants</code>, <code>fs.constants</code>, and <code>crypto.constants</code> into one merged object, matching Node's deprecated <code>node:constants</code> module. The <code>node:constants</code> / <code>fs.constants</code> prototype is frozen. Runs on both <code>vjs</code> and native <code>vjs-lite</code>; not available on <code>wasm32</code>.</div>
</div>

## Example

```ts
import constants from "node:constants";

console.log(constants.ENOENT, constants.SIGHUP, constants.F_OK);
```

<div class="vael-api-toc">
<div class="vael-api-toc-title">API Symbols</div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Constants (240)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#rtld_lazy"><div class="vael-api-toc-name"><code>RTLD_LAZY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rtld_now"><div class="vael-api-toc-name"><code>RTLD_NOW</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rtld_global"><div class="vael-api-toc-name"><code>RTLD_GLOBAL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rtld_local"><div class="vael-api-toc-name"><code>RTLD_LOCAL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rtld_deepbind"><div class="vael-api-toc-name"><code>RTLD_DEEPBIND</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#e2big"><div class="vael-api-toc-name"><code>E2BIG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eacces"><div class="vael-api-toc-name"><code>EACCES</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eaddrinuse"><div class="vael-api-toc-name"><code>EADDRINUSE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eaddrnotavail"><div class="vael-api-toc-name"><code>EADDRNOTAVAIL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eafnosupport"><div class="vael-api-toc-name"><code>EAFNOSUPPORT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eagain"><div class="vael-api-toc-name"><code>EAGAIN</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ealready"><div class="vael-api-toc-name"><code>EALREADY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ebadf"><div class="vael-api-toc-name"><code>EBADF</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ebadmsg"><div class="vael-api-toc-name"><code>EBADMSG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ebusy"><div class="vael-api-toc-name"><code>EBUSY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ecanceled"><div class="vael-api-toc-name"><code>ECANCELED</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#echild"><div class="vael-api-toc-name"><code>ECHILD</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#econnaborted"><div class="vael-api-toc-name"><code>ECONNABORTED</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#econnrefused"><div class="vael-api-toc-name"><code>ECONNREFUSED</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#econnreset"><div class="vael-api-toc-name"><code>ECONNRESET</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#edeadlk"><div class="vael-api-toc-name"><code>EDEADLK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#edestaddrreq"><div class="vael-api-toc-name"><code>EDESTADDRREQ</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#edom"><div class="vael-api-toc-name"><code>EDOM</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#edquot"><div class="vael-api-toc-name"><code>EDQUOT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eexist"><div class="vael-api-toc-name"><code>EEXIST</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#efault"><div class="vael-api-toc-name"><code>EFAULT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#efbig"><div class="vael-api-toc-name"><code>EFBIG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ehostunreach"><div class="vael-api-toc-name"><code>EHOSTUNREACH</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eidrm"><div class="vael-api-toc-name"><code>EIDRM</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eilseq"><div class="vael-api-toc-name"><code>EILSEQ</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#einprogress"><div class="vael-api-toc-name"><code>EINPROGRESS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eintr"><div class="vael-api-toc-name"><code>EINTR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#einval"><div class="vael-api-toc-name"><code>EINVAL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eio"><div class="vael-api-toc-name"><code>EIO</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eisconn"><div class="vael-api-toc-name"><code>EISCONN</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eisdir"><div class="vael-api-toc-name"><code>EISDIR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eloop"><div class="vael-api-toc-name"><code>ELOOP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#emfile"><div class="vael-api-toc-name"><code>EMFILE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#emlink"><div class="vael-api-toc-name"><code>EMLINK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#emsgsize"><div class="vael-api-toc-name"><code>EMSGSIZE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#emultihop"><div class="vael-api-toc-name"><code>EMULTIHOP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enametoolong"><div class="vael-api-toc-name"><code>ENAMETOOLONG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enetdown"><div class="vael-api-toc-name"><code>ENETDOWN</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enetreset"><div class="vael-api-toc-name"><code>ENETRESET</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enetunreach"><div class="vael-api-toc-name"><code>ENETUNREACH</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enfile"><div class="vael-api-toc-name"><code>ENFILE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enobufs"><div class="vael-api-toc-name"><code>ENOBUFS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enodata"><div class="vael-api-toc-name"><code>ENODATA</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enodev"><div class="vael-api-toc-name"><code>ENODEV</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enoent"><div class="vael-api-toc-name"><code>ENOENT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enoexec"><div class="vael-api-toc-name"><code>ENOEXEC</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enolck"><div class="vael-api-toc-name"><code>ENOLCK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enolink"><div class="vael-api-toc-name"><code>ENOLINK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enomem"><div class="vael-api-toc-name"><code>ENOMEM</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enomsg"><div class="vael-api-toc-name"><code>ENOMSG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enoprotoopt"><div class="vael-api-toc-name"><code>ENOPROTOOPT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enospc"><div class="vael-api-toc-name"><code>ENOSPC</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enosr"><div class="vael-api-toc-name"><code>ENOSR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enostr"><div class="vael-api-toc-name"><code>ENOSTR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enosys"><div class="vael-api-toc-name"><code>ENOSYS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enotconn"><div class="vael-api-toc-name"><code>ENOTCONN</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enotdir"><div class="vael-api-toc-name"><code>ENOTDIR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enotempty"><div class="vael-api-toc-name"><code>ENOTEMPTY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enotsock"><div class="vael-api-toc-name"><code>ENOTSOCK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enotsup"><div class="vael-api-toc-name"><code>ENOTSUP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enotty"><div class="vael-api-toc-name"><code>ENOTTY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#enxio"><div class="vael-api-toc-name"><code>ENXIO</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eopnotsupp"><div class="vael-api-toc-name"><code>EOPNOTSUPP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eoverflow"><div class="vael-api-toc-name"><code>EOVERFLOW</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eperm"><div class="vael-api-toc-name"><code>EPERM</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#epipe"><div class="vael-api-toc-name"><code>EPIPE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eproto"><div class="vael-api-toc-name"><code>EPROTO</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eprotonosupport"><div class="vael-api-toc-name"><code>EPROTONOSUPPORT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#eprototype"><div class="vael-api-toc-name"><code>EPROTOTYPE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#erange"><div class="vael-api-toc-name"><code>ERANGE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#erofs"><div class="vael-api-toc-name"><code>EROFS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#espipe"><div class="vael-api-toc-name"><code>ESPIPE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#esrch"><div class="vael-api-toc-name"><code>ESRCH</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#estale"><div class="vael-api-toc-name"><code>ESTALE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#etime"><div class="vael-api-toc-name"><code>ETIME</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#etimedout"><div class="vael-api-toc-name"><code>ETIMEDOUT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#etxtbsy"><div class="vael-api-toc-name"><code>ETXTBSY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ewouldblock"><div class="vael-api-toc-name"><code>EWOULDBLOCK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#exdev"><div class="vael-api-toc-name"><code>EXDEV</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#priority_low"><div class="vael-api-toc-name"><code>PRIORITY_LOW</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#priority_below_normal"><div class="vael-api-toc-name"><code>PRIORITY_BELOW_NORMAL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#priority_normal"><div class="vael-api-toc-name"><code>PRIORITY_NORMAL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#priority_above_normal"><div class="vael-api-toc-name"><code>PRIORITY_ABOVE_NORMAL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#priority_high"><div class="vael-api-toc-name"><code>PRIORITY_HIGH</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#priority_highest"><div class="vael-api-toc-name"><code>PRIORITY_HIGHEST</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sighup"><div class="vael-api-toc-name"><code>SIGHUP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigint"><div class="vael-api-toc-name"><code>SIGINT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigquit"><div class="vael-api-toc-name"><code>SIGQUIT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigill"><div class="vael-api-toc-name"><code>SIGILL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigtrap"><div class="vael-api-toc-name"><code>SIGTRAP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigabrt"><div class="vael-api-toc-name"><code>SIGABRT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigiot"><div class="vael-api-toc-name"><code>SIGIOT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigbus"><div class="vael-api-toc-name"><code>SIGBUS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigfpe"><div class="vael-api-toc-name"><code>SIGFPE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigkill"><div class="vael-api-toc-name"><code>SIGKILL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigusr1"><div class="vael-api-toc-name"><code>SIGUSR1</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigsegv"><div class="vael-api-toc-name"><code>SIGSEGV</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigusr2"><div class="vael-api-toc-name"><code>SIGUSR2</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigpipe"><div class="vael-api-toc-name"><code>SIGPIPE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigalrm"><div class="vael-api-toc-name"><code>SIGALRM</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigterm"><div class="vael-api-toc-name"><code>SIGTERM</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigchld"><div class="vael-api-toc-name"><code>SIGCHLD</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigstkflt"><div class="vael-api-toc-name"><code>SIGSTKFLT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigcont"><div class="vael-api-toc-name"><code>SIGCONT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigstop"><div class="vael-api-toc-name"><code>SIGSTOP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigtstp"><div class="vael-api-toc-name"><code>SIGTSTP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigttin"><div class="vael-api-toc-name"><code>SIGTTIN</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigttou"><div class="vael-api-toc-name"><code>SIGTTOU</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigurg"><div class="vael-api-toc-name"><code>SIGURG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigxcpu"><div class="vael-api-toc-name"><code>SIGXCPU</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigxfsz"><div class="vael-api-toc-name"><code>SIGXFSZ</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigvtalrm"><div class="vael-api-toc-name"><code>SIGVTALRM</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigprof"><div class="vael-api-toc-name"><code>SIGPROF</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigwinch"><div class="vael-api-toc-name"><code>SIGWINCH</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigio"><div class="vael-api-toc-name"><code>SIGIO</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigpoll"><div class="vael-api-toc-name"><code>SIGPOLL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigpwr"><div class="vael-api-toc-name"><code>SIGPWR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#sigsys"><div class="vael-api-toc-name"><code>SIGSYS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_symlink_dir"><div class="vael-api-toc-name"><code>UV_FS_SYMLINK_DIR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_symlink_junction"><div class="vael-api-toc-name"><code>UV_FS_SYMLINK_JUNCTION</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_rdonly"><div class="vael-api-toc-name"><code>O_RDONLY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_wronly"><div class="vael-api-toc-name"><code>O_WRONLY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_rdwr"><div class="vael-api-toc-name"><code>O_RDWR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_dirent_unknown"><div class="vael-api-toc-name"><code>UV_DIRENT_UNKNOWN</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_dirent_file"><div class="vael-api-toc-name"><code>UV_DIRENT_FILE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_dirent_dir"><div class="vael-api-toc-name"><code>UV_DIRENT_DIR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_dirent_link"><div class="vael-api-toc-name"><code>UV_DIRENT_LINK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_dirent_fifo"><div class="vael-api-toc-name"><code>UV_DIRENT_FIFO</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_dirent_socket"><div class="vael-api-toc-name"><code>UV_DIRENT_SOCKET</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_dirent_char"><div class="vael-api-toc-name"><code>UV_DIRENT_CHAR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_dirent_block"><div class="vael-api-toc-name"><code>UV_DIRENT_BLOCK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ifmt"><div class="vael-api-toc-name"><code>S_IFMT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ifreg"><div class="vael-api-toc-name"><code>S_IFREG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ifdir"><div class="vael-api-toc-name"><code>S_IFDIR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ifchr"><div class="vael-api-toc-name"><code>S_IFCHR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ifblk"><div class="vael-api-toc-name"><code>S_IFBLK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ififo"><div class="vael-api-toc-name"><code>S_IFIFO</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_iflnk"><div class="vael-api-toc-name"><code>S_IFLNK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ifsock"><div class="vael-api-toc-name"><code>S_IFSOCK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_creat"><div class="vael-api-toc-name"><code>O_CREAT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_excl"><div class="vael-api-toc-name"><code>O_EXCL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_o_filemap"><div class="vael-api-toc-name"><code>UV_FS_O_FILEMAP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_o_temporary"><div class="vael-api-toc-name"><code>UV_FS_O_TEMPORARY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_o_short_lived"><div class="vael-api-toc-name"><code>UV_FS_O_SHORT_LIVED</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_o_sequential"><div class="vael-api-toc-name"><code>UV_FS_O_SEQUENTIAL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_o_random"><div class="vael-api-toc-name"><code>UV_FS_O_RANDOM</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_noctty"><div class="vael-api-toc-name"><code>O_NOCTTY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_trunc"><div class="vael-api-toc-name"><code>O_TRUNC</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_append"><div class="vael-api-toc-name"><code>O_APPEND</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_directory"><div class="vael-api-toc-name"><code>O_DIRECTORY</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_noatime"><div class="vael-api-toc-name"><code>O_NOATIME</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_nofollow"><div class="vael-api-toc-name"><code>O_NOFOLLOW</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_sync"><div class="vael-api-toc-name"><code>O_SYNC</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_dsync"><div class="vael-api-toc-name"><code>O_DSYNC</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_direct"><div class="vael-api-toc-name"><code>O_DIRECT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#o_nonblock"><div class="vael-api-toc-name"><code>O_NONBLOCK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_irwxu"><div class="vael-api-toc-name"><code>S_IRWXU</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_irusr"><div class="vael-api-toc-name"><code>S_IRUSR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_iwusr"><div class="vael-api-toc-name"><code>S_IWUSR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ixusr"><div class="vael-api-toc-name"><code>S_IXUSR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_irwxg"><div class="vael-api-toc-name"><code>S_IRWXG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_irgrp"><div class="vael-api-toc-name"><code>S_IRGRP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_iwgrp"><div class="vael-api-toc-name"><code>S_IWGRP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ixgrp"><div class="vael-api-toc-name"><code>S_IXGRP</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_irwxo"><div class="vael-api-toc-name"><code>S_IRWXO</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_iroth"><div class="vael-api-toc-name"><code>S_IROTH</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_iwoth"><div class="vael-api-toc-name"><code>S_IWOTH</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#s_ixoth"><div class="vael-api-toc-name"><code>S_IXOTH</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#f_ok"><div class="vael-api-toc-name"><code>F_OK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#r_ok"><div class="vael-api-toc-name"><code>R_OK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#w_ok"><div class="vael-api-toc-name"><code>W_OK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#x_ok"><div class="vael-api-toc-name"><code>X_OK</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_copyfile_excl"><div class="vael-api-toc-name"><code>UV_FS_COPYFILE_EXCL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#copyfile_excl"><div class="vael-api-toc-name"><code>COPYFILE_EXCL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_copyfile_ficlone"><div class="vael-api-toc-name"><code>UV_FS_COPYFILE_FICLONE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#copyfile_ficlone"><div class="vael-api-toc-name"><code>COPYFILE_FICLONE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#uv_fs_copyfile_ficlone_force"><div class="vael-api-toc-name"><code>UV_FS_COPYFILE_FICLONE_FORCE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#copyfile_ficlone_force"><div class="vael-api-toc-name"><code>COPYFILE_FICLONE_FORCE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#openssl_version_number"><div class="vael-api-toc-name"><code>OPENSSL_VERSION_NUMBER</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_all"><div class="vael-api-toc-name"><code>SSL_OP_ALL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_allow_no_dhe_kex"><div class="vael-api-toc-name"><code>SSL_OP_ALLOW_NO_DHE_KEX</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_allow_unsafe_legacy_renegotiation"><div class="vael-api-toc-name"><code>SSL_OP_ALLOW_UNSAFE_LEGACY_RENEGOTIATION</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_cipher_server_preference"><div class="vael-api-toc-name"><code>SSL_OP_CIPHER_SERVER_PREFERENCE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_cisco_anyconnect"><div class="vael-api-toc-name"><code>SSL_OP_CISCO_ANYCONNECT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_cookie_exchange"><div class="vael-api-toc-name"><code>SSL_OP_COOKIE_EXCHANGE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_cryptopro_tlsext_bug"><div class="vael-api-toc-name"><code>SSL_OP_CRYPTOPRO_TLSEXT_BUG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_dont_insert_empty_fragments"><div class="vael-api-toc-name"><code>SSL_OP_DONT_INSERT_EMPTY_FRAGMENTS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_legacy_server_connect"><div class="vael-api-toc-name"><code>SSL_OP_LEGACY_SERVER_CONNECT</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_compression"><div class="vael-api-toc-name"><code>SSL_OP_NO_COMPRESSION</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_encrypt_then_mac"><div class="vael-api-toc-name"><code>SSL_OP_NO_ENCRYPT_THEN_MAC</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_query_mtu"><div class="vael-api-toc-name"><code>SSL_OP_NO_QUERY_MTU</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_renegotiation"><div class="vael-api-toc-name"><code>SSL_OP_NO_RENEGOTIATION</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_session_resumption_on_renegotiation"><div class="vael-api-toc-name"><code>SSL_OP_NO_SESSION_RESUMPTION_ON_RENEGOTIATION</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_sslv2"><div class="vael-api-toc-name"><code>SSL_OP_NO_SSLv2</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_sslv3"><div class="vael-api-toc-name"><code>SSL_OP_NO_SSLv3</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_ticket"><div class="vael-api-toc-name"><code>SSL_OP_NO_TICKET</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_tlsv1"><div class="vael-api-toc-name"><code>SSL_OP_NO_TLSv1</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_tlsv1_1"><div class="vael-api-toc-name"><code>SSL_OP_NO_TLSv1_1</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_tlsv1_2"><div class="vael-api-toc-name"><code>SSL_OP_NO_TLSv1_2</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_no_tlsv1_3"><div class="vael-api-toc-name"><code>SSL_OP_NO_TLSv1_3</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_prioritize_chacha"><div class="vael-api-toc-name"><code>SSL_OP_PRIORITIZE_CHACHA</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#ssl_op_tls_rollback_bug"><div class="vael-api-toc-name"><code>SSL_OP_TLS_ROLLBACK_BUG</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_rsa"><div class="vael-api-toc-name"><code>ENGINE_METHOD_RSA</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_dsa"><div class="vael-api-toc-name"><code>ENGINE_METHOD_DSA</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_dh"><div class="vael-api-toc-name"><code>ENGINE_METHOD_DH</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_rand"><div class="vael-api-toc-name"><code>ENGINE_METHOD_RAND</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_ec"><div class="vael-api-toc-name"><code>ENGINE_METHOD_EC</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_ciphers"><div class="vael-api-toc-name"><code>ENGINE_METHOD_CIPHERS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_digests"><div class="vael-api-toc-name"><code>ENGINE_METHOD_DIGESTS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_pkey_meths"><div class="vael-api-toc-name"><code>ENGINE_METHOD_PKEY_METHS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_pkey_asn1_meths"><div class="vael-api-toc-name"><code>ENGINE_METHOD_PKEY_ASN1_METHS</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_all"><div class="vael-api-toc-name"><code>ENGINE_METHOD_ALL</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#engine_method_none"><div class="vael-api-toc-name"><code>ENGINE_METHOD_NONE</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#dh_check_p_not_safe_prime"><div class="vael-api-toc-name"><code>DH_CHECK_P_NOT_SAFE_PRIME</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#dh_check_p_not_prime"><div class="vael-api-toc-name"><code>DH_CHECK_P_NOT_PRIME</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#dh_unable_to_check_generator"><div class="vael-api-toc-name"><code>DH_UNABLE_TO_CHECK_GENERATOR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#dh_not_suitable_generator"><div class="vael-api-toc-name"><code>DH_NOT_SUITABLE_GENERATOR</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rsa_pkcs1_padding"><div class="vael-api-toc-name"><code>RSA_PKCS1_PADDING</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rsa_sslv23_padding"><div class="vael-api-toc-name"><code>RSA_SSLV23_PADDING</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rsa_no_padding"><div class="vael-api-toc-name"><code>RSA_NO_PADDING</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rsa_pkcs1_oaep_padding"><div class="vael-api-toc-name"><code>RSA_PKCS1_OAEP_PADDING</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rsa_x931_padding"><div class="vael-api-toc-name"><code>RSA_X931_PADDING</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rsa_pkcs1_pss_padding"><div class="vael-api-toc-name"><code>RSA_PKCS1_PSS_PADDING</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rsa_pss_saltlen_digest"><div class="vael-api-toc-name"><code>RSA_PSS_SALTLEN_DIGEST</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rsa_pss_saltlen_max_sign"><div class="vael-api-toc-name"><code>RSA_PSS_SALTLEN_MAX_SIGN</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#rsa_pss_saltlen_auto"><div class="vael-api-toc-name"><code>RSA_PSS_SALTLEN_AUTO</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#defaultcorecipherlist"><div class="vael-api-toc-name"><code>defaultCoreCipherList</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#tls1_version"><div class="vael-api-toc-name"><code>TLS1_VERSION</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#tls1_1_version"><div class="vael-api-toc-name"><code>TLS1_1_VERSION</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#tls1_2_version"><div class="vael-api-toc-name"><code>TLS1_2_VERSION</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#tls1_3_version"><div class="vael-api-toc-name"><code>TLS1_3_VERSION</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#point_conversion_compressed"><div class="vael-api-toc-name"><code>POINT_CONVERSION_COMPRESSED</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#point_conversion_uncompressed"><div class="vael-api-toc-name"><code>POINT_CONVERSION_UNCOMPRESSED</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#point_conversion_hybrid"><div class="vael-api-toc-name"><code>POINT_CONVERSION_HYBRID</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
<a class="vael-api-toc-item" href="#defaultcipherlist"><div class="vael-api-toc-name"><code>defaultCipherList</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc"></div></a>
</div></div>
<div class="vael-api-toc-group">
<div class="vael-api-toc-cat">Default Export (1)</div>
<div class="vael-api-toc-grid">
<a class="vael-api-toc-item" href="#default-export-1"><div class="vael-api-toc-name"><code>default export</code><span class="vael-api-toc-badges"><span class="vael-pill vael-pill-since">v0.0.0-alpha.13</span></span></div><div class="vael-api-toc-desc">Default export of the merged constants object. The runtime object is frozen, so every property is <code>readonly</code> (NCONST-12).</div></a>
</div></div>
</div>

## Constants

### RTLD_LAZY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RTLD_LAZY: <span class="vael-tok-kw">number</span>;</code></pre>

### RTLD_NOW

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RTLD_NOW: <span class="vael-tok-kw">number</span>;</code></pre>

### RTLD_GLOBAL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RTLD_GLOBAL: <span class="vael-tok-kw">number</span>;</code></pre>

### RTLD_LOCAL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RTLD_LOCAL: <span class="vael-tok-kw">number</span>;</code></pre>

### RTLD_DEEPBIND

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RTLD_DEEPBIND: <span class="vael-tok-kw">number</span>;</code></pre>

### E2BIG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> E2BIG: <span class="vael-tok-kw">number</span>;</code></pre>

### EACCES

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EACCES: <span class="vael-tok-kw">number</span>;</code></pre>

### EADDRINUSE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EADDRINUSE: <span class="vael-tok-kw">number</span>;</code></pre>

### EADDRNOTAVAIL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EADDRNOTAVAIL: <span class="vael-tok-kw">number</span>;</code></pre>

### EAFNOSUPPORT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EAFNOSUPPORT: <span class="vael-tok-kw">number</span>;</code></pre>

### EAGAIN

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EAGAIN: <span class="vael-tok-kw">number</span>;</code></pre>

### EALREADY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EALREADY: <span class="vael-tok-kw">number</span>;</code></pre>

### EBADF

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EBADF: <span class="vael-tok-kw">number</span>;</code></pre>

### EBADMSG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EBADMSG: <span class="vael-tok-kw">number</span>;</code></pre>

### EBUSY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EBUSY: <span class="vael-tok-kw">number</span>;</code></pre>

### ECANCELED

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ECANCELED: <span class="vael-tok-kw">number</span>;</code></pre>

### ECHILD

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ECHILD: <span class="vael-tok-kw">number</span>;</code></pre>

### ECONNABORTED

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ECONNABORTED: <span class="vael-tok-kw">number</span>;</code></pre>

### ECONNREFUSED

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ECONNREFUSED: <span class="vael-tok-kw">number</span>;</code></pre>

### ECONNRESET

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ECONNRESET: <span class="vael-tok-kw">number</span>;</code></pre>

### EDEADLK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EDEADLK: <span class="vael-tok-kw">number</span>;</code></pre>

### EDESTADDRREQ

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EDESTADDRREQ: <span class="vael-tok-kw">number</span>;</code></pre>

### EDOM

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EDOM: <span class="vael-tok-kw">number</span>;</code></pre>

### EDQUOT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EDQUOT: <span class="vael-tok-kw">number</span>;</code></pre>

### EEXIST

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EEXIST: <span class="vael-tok-kw">number</span>;</code></pre>

### EFAULT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EFAULT: <span class="vael-tok-kw">number</span>;</code></pre>

### EFBIG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EFBIG: <span class="vael-tok-kw">number</span>;</code></pre>

### EHOSTUNREACH

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EHOSTUNREACH: <span class="vael-tok-kw">number</span>;</code></pre>

### EIDRM

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EIDRM: <span class="vael-tok-kw">number</span>;</code></pre>

### EILSEQ

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EILSEQ: <span class="vael-tok-kw">number</span>;</code></pre>

### EINPROGRESS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EINPROGRESS: <span class="vael-tok-kw">number</span>;</code></pre>

### EINTR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EINTR: <span class="vael-tok-kw">number</span>;</code></pre>

### EINVAL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EINVAL: <span class="vael-tok-kw">number</span>;</code></pre>

### EIO

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EIO: <span class="vael-tok-kw">number</span>;</code></pre>

### EISCONN

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EISCONN: <span class="vael-tok-kw">number</span>;</code></pre>

### EISDIR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EISDIR: <span class="vael-tok-kw">number</span>;</code></pre>

### ELOOP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ELOOP: <span class="vael-tok-kw">number</span>;</code></pre>

### EMFILE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EMFILE: <span class="vael-tok-kw">number</span>;</code></pre>

### EMLINK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EMLINK: <span class="vael-tok-kw">number</span>;</code></pre>

### EMSGSIZE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EMSGSIZE: <span class="vael-tok-kw">number</span>;</code></pre>

### EMULTIHOP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EMULTIHOP: <span class="vael-tok-kw">number</span>;</code></pre>

### ENAMETOOLONG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENAMETOOLONG: <span class="vael-tok-kw">number</span>;</code></pre>

### ENETDOWN

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENETDOWN: <span class="vael-tok-kw">number</span>;</code></pre>

### ENETRESET

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENETRESET: <span class="vael-tok-kw">number</span>;</code></pre>

### ENETUNREACH

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENETUNREACH: <span class="vael-tok-kw">number</span>;</code></pre>

### ENFILE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENFILE: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOBUFS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOBUFS: <span class="vael-tok-kw">number</span>;</code></pre>

### ENODATA

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENODATA: <span class="vael-tok-kw">number</span>;</code></pre>

### ENODEV

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENODEV: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOENT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOENT: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOEXEC

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOEXEC: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOLCK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOLCK: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOLINK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOLINK: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOMEM

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOMEM: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOMSG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOMSG: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOPROTOOPT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOPROTOOPT: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOSPC

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOSPC: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOSR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOSR: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOSTR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOSTR: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOSYS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOSYS: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOTCONN

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOTCONN: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOTDIR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOTDIR: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOTEMPTY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOTEMPTY: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOTSOCK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOTSOCK: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOTSUP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOTSUP: <span class="vael-tok-kw">number</span>;</code></pre>

### ENOTTY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENOTTY: <span class="vael-tok-kw">number</span>;</code></pre>

### ENXIO

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENXIO: <span class="vael-tok-kw">number</span>;</code></pre>

### EOPNOTSUPP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EOPNOTSUPP: <span class="vael-tok-kw">number</span>;</code></pre>

### EOVERFLOW

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EOVERFLOW: <span class="vael-tok-kw">number</span>;</code></pre>

### EPERM

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EPERM: <span class="vael-tok-kw">number</span>;</code></pre>

### EPIPE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EPIPE: <span class="vael-tok-kw">number</span>;</code></pre>

### EPROTO

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EPROTO: <span class="vael-tok-kw">number</span>;</code></pre>

### EPROTONOSUPPORT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EPROTONOSUPPORT: <span class="vael-tok-kw">number</span>;</code></pre>

### EPROTOTYPE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EPROTOTYPE: <span class="vael-tok-kw">number</span>;</code></pre>

### ERANGE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ERANGE: <span class="vael-tok-kw">number</span>;</code></pre>

### EROFS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EROFS: <span class="vael-tok-kw">number</span>;</code></pre>

### ESPIPE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ESPIPE: <span class="vael-tok-kw">number</span>;</code></pre>

### ESRCH

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ESRCH: <span class="vael-tok-kw">number</span>;</code></pre>

### ESTALE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ESTALE: <span class="vael-tok-kw">number</span>;</code></pre>

### ETIME

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ETIME: <span class="vael-tok-kw">number</span>;</code></pre>

### ETIMEDOUT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ETIMEDOUT: <span class="vael-tok-kw">number</span>;</code></pre>

### ETXTBSY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ETXTBSY: <span class="vael-tok-kw">number</span>;</code></pre>

### EWOULDBLOCK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EWOULDBLOCK: <span class="vael-tok-kw">number</span>;</code></pre>

### EXDEV

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> EXDEV: <span class="vael-tok-kw">number</span>;</code></pre>

### PRIORITY_LOW

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> PRIORITY_LOW: <span class="vael-tok-kw">number</span>;</code></pre>

### PRIORITY_BELOW_NORMAL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> PRIORITY_BELOW_NORMAL: <span class="vael-tok-kw">number</span>;</code></pre>

### PRIORITY_NORMAL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> PRIORITY_NORMAL: <span class="vael-tok-kw">number</span>;</code></pre>

### PRIORITY_ABOVE_NORMAL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> PRIORITY_ABOVE_NORMAL: <span class="vael-tok-kw">number</span>;</code></pre>

### PRIORITY_HIGH

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> PRIORITY_HIGH: <span class="vael-tok-kw">number</span>;</code></pre>

### PRIORITY_HIGHEST

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> PRIORITY_HIGHEST: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGHUP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGHUP: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGINT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGINT: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGQUIT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGQUIT: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGILL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGILL: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGTRAP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGTRAP: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGABRT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGABRT: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGIOT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGIOT: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGBUS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGBUS: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGFPE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGFPE: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGKILL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGKILL: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGUSR1

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGUSR1: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGSEGV

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGSEGV: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGUSR2

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGUSR2: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGPIPE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGPIPE: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGALRM

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGALRM: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGTERM

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGTERM: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGCHLD

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGCHLD: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGSTKFLT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGSTKFLT: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGCONT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGCONT: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGSTOP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGSTOP: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGTSTP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGTSTP: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGTTIN

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGTTIN: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGTTOU

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGTTOU: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGURG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGURG: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGXCPU

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGXCPU: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGXFSZ

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGXFSZ: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGVTALRM

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGVTALRM: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGPROF

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGPROF: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGWINCH

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGWINCH: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGIO

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGIO: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGPOLL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGPOLL: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGPWR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGPWR: <span class="vael-tok-kw">number</span>;</code></pre>

### SIGSYS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SIGSYS: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_SYMLINK_DIR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_SYMLINK_DIR: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_SYMLINK_JUNCTION

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_SYMLINK_JUNCTION: <span class="vael-tok-kw">number</span>;</code></pre>

### O_RDONLY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_RDONLY: <span class="vael-tok-kw">number</span>;</code></pre>

### O_WRONLY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_WRONLY: <span class="vael-tok-kw">number</span>;</code></pre>

### O_RDWR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_RDWR: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_DIRENT_UNKNOWN

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_DIRENT_UNKNOWN: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_DIRENT_FILE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_DIRENT_FILE: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_DIRENT_DIR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_DIRENT_DIR: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_DIRENT_LINK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_DIRENT_LINK: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_DIRENT_FIFO

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_DIRENT_FIFO: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_DIRENT_SOCKET

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_DIRENT_SOCKET: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_DIRENT_CHAR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_DIRENT_CHAR: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_DIRENT_BLOCK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_DIRENT_BLOCK: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IFMT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IFMT: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IFREG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IFREG: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IFDIR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IFDIR: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IFCHR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IFCHR: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IFBLK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IFBLK: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IFIFO

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IFIFO: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IFLNK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IFLNK: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IFSOCK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IFSOCK: <span class="vael-tok-kw">number</span>;</code></pre>

### O_CREAT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_CREAT: <span class="vael-tok-kw">number</span>;</code></pre>

### O_EXCL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_EXCL: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_O_FILEMAP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_O_FILEMAP: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_O_TEMPORARY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_O_TEMPORARY: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_O_SHORT_LIVED

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_O_SHORT_LIVED: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_O_SEQUENTIAL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_O_SEQUENTIAL: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_O_RANDOM

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_O_RANDOM: <span class="vael-tok-kw">number</span>;</code></pre>

### O_NOCTTY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_NOCTTY: <span class="vael-tok-kw">number</span>;</code></pre>

### O_TRUNC

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_TRUNC: <span class="vael-tok-kw">number</span>;</code></pre>

### O_APPEND

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_APPEND: <span class="vael-tok-kw">number</span>;</code></pre>

### O_DIRECTORY

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_DIRECTORY: <span class="vael-tok-kw">number</span>;</code></pre>

### O_NOATIME

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_NOATIME: <span class="vael-tok-kw">number</span>;</code></pre>

### O_NOFOLLOW

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_NOFOLLOW: <span class="vael-tok-kw">number</span>;</code></pre>

### O_SYNC

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_SYNC: <span class="vael-tok-kw">number</span>;</code></pre>

### O_DSYNC

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_DSYNC: <span class="vael-tok-kw">number</span>;</code></pre>

### O_DIRECT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_DIRECT: <span class="vael-tok-kw">number</span>;</code></pre>

### O_NONBLOCK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> O_NONBLOCK: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IRWXU

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IRWXU: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IRUSR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IRUSR: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IWUSR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IWUSR: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IXUSR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IXUSR: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IRWXG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IRWXG: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IRGRP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IRGRP: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IWGRP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IWGRP: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IXGRP

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IXGRP: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IRWXO

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IRWXO: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IROTH

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IROTH: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IWOTH

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IWOTH: <span class="vael-tok-kw">number</span>;</code></pre>

### S_IXOTH

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> S_IXOTH: <span class="vael-tok-kw">number</span>;</code></pre>

### F_OK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> F_OK: <span class="vael-tok-kw">number</span>;</code></pre>

### R_OK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> R_OK: <span class="vael-tok-kw">number</span>;</code></pre>

### W_OK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> W_OK: <span class="vael-tok-kw">number</span>;</code></pre>

### X_OK

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> X_OK: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_COPYFILE_EXCL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_COPYFILE_EXCL: <span class="vael-tok-kw">number</span>;</code></pre>

### COPYFILE_EXCL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> COPYFILE_EXCL: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_COPYFILE_FICLONE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_COPYFILE_FICLONE: <span class="vael-tok-kw">number</span>;</code></pre>

### COPYFILE_FICLONE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> COPYFILE_FICLONE: <span class="vael-tok-kw">number</span>;</code></pre>

### UV_FS_COPYFILE_FICLONE_FORCE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> UV_FS_COPYFILE_FICLONE_FORCE: <span class="vael-tok-kw">number</span>;</code></pre>

### COPYFILE_FICLONE_FORCE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> COPYFILE_FICLONE_FORCE: <span class="vael-tok-kw">number</span>;</code></pre>

### OPENSSL_VERSION_NUMBER

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> OPENSSL_VERSION_NUMBER: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_ALL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_ALL: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_ALLOW_NO_DHE_KEX

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_ALLOW_NO_DHE_KEX: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_ALLOW_UNSAFE_LEGACY_RENEGOTIATION

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_ALLOW_UNSAFE_LEGACY_RENEGOTIATION: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_CIPHER_SERVER_PREFERENCE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_CIPHER_SERVER_PREFERENCE: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_CISCO_ANYCONNECT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_CISCO_ANYCONNECT: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_COOKIE_EXCHANGE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_COOKIE_EXCHANGE: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_CRYPTOPRO_TLSEXT_BUG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_CRYPTOPRO_TLSEXT_BUG: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_DONT_INSERT_EMPTY_FRAGMENTS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_DONT_INSERT_EMPTY_FRAGMENTS: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_LEGACY_SERVER_CONNECT

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_LEGACY_SERVER_CONNECT: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_COMPRESSION

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_COMPRESSION: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_ENCRYPT_THEN_MAC

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_ENCRYPT_THEN_MAC: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_QUERY_MTU

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_QUERY_MTU: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_RENEGOTIATION

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_RENEGOTIATION: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_SESSION_RESUMPTION_ON_RENEGOTIATION

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_SESSION_RESUMPTION_ON_RENEGOTIATION: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_SSLv2

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_SSLv2: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_SSLv3

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_SSLv3: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_TICKET

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_TICKET: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_TLSv1

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_TLSv1: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_TLSv1_1

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_TLSv1_1: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_TLSv1_2

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_TLSv1_2: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_NO_TLSv1_3

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_NO_TLSv1_3: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_PRIORITIZE_CHACHA

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_PRIORITIZE_CHACHA: <span class="vael-tok-kw">number</span>;</code></pre>

### SSL_OP_TLS_ROLLBACK_BUG

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> SSL_OP_TLS_ROLLBACK_BUG: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_RSA

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_RSA: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_DSA

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_DSA: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_DH

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_DH: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_RAND

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_RAND: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_EC

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_EC: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_CIPHERS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_CIPHERS: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_DIGESTS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_DIGESTS: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_PKEY_METHS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_PKEY_METHS: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_PKEY_ASN1_METHS

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_PKEY_ASN1_METHS: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_ALL

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_ALL: <span class="vael-tok-kw">number</span>;</code></pre>

### ENGINE_METHOD_NONE

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> ENGINE_METHOD_NONE: <span class="vael-tok-kw">number</span>;</code></pre>

### DH_CHECK_P_NOT_SAFE_PRIME

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> DH_CHECK_P_NOT_SAFE_PRIME: <span class="vael-tok-kw">number</span>;</code></pre>

### DH_CHECK_P_NOT_PRIME

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> DH_CHECK_P_NOT_PRIME: <span class="vael-tok-kw">number</span>;</code></pre>

### DH_UNABLE_TO_CHECK_GENERATOR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> DH_UNABLE_TO_CHECK_GENERATOR: <span class="vael-tok-kw">number</span>;</code></pre>

### DH_NOT_SUITABLE_GENERATOR

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> DH_NOT_SUITABLE_GENERATOR: <span class="vael-tok-kw">number</span>;</code></pre>

### RSA_PKCS1_PADDING

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RSA_PKCS1_PADDING: <span class="vael-tok-kw">number</span>;</code></pre>

### RSA_SSLV23_PADDING

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RSA_SSLV23_PADDING: <span class="vael-tok-kw">number</span>;</code></pre>

### RSA_NO_PADDING

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RSA_NO_PADDING: <span class="vael-tok-kw">number</span>;</code></pre>

### RSA_PKCS1_OAEP_PADDING

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RSA_PKCS1_OAEP_PADDING: <span class="vael-tok-kw">number</span>;</code></pre>

### RSA_X931_PADDING

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RSA_X931_PADDING: <span class="vael-tok-kw">number</span>;</code></pre>

### RSA_PKCS1_PSS_PADDING

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RSA_PKCS1_PSS_PADDING: <span class="vael-tok-kw">number</span>;</code></pre>

### RSA_PSS_SALTLEN_DIGEST

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RSA_PSS_SALTLEN_DIGEST: <span class="vael-tok-kw">number</span>;</code></pre>

### RSA_PSS_SALTLEN_MAX_SIGN

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RSA_PSS_SALTLEN_MAX_SIGN: <span class="vael-tok-kw">number</span>;</code></pre>

### RSA_PSS_SALTLEN_AUTO

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> RSA_PSS_SALTLEN_AUTO: <span class="vael-tok-kw">number</span>;</code></pre>

### defaultCoreCipherList

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> defaultCoreCipherList: <span class="vael-tok-kw">string</span>;</code></pre>

### TLS1_VERSION

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> TLS1_VERSION: <span class="vael-tok-kw">number</span>;</code></pre>

### TLS1_1_VERSION

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> TLS1_1_VERSION: <span class="vael-tok-kw">number</span>;</code></pre>

### TLS1_2_VERSION

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> TLS1_2_VERSION: <span class="vael-tok-kw">number</span>;</code></pre>

### TLS1_3_VERSION

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> TLS1_3_VERSION: <span class="vael-tok-kw">number</span>;</code></pre>

### POINT_CONVERSION_COMPRESSED

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> POINT_CONVERSION_COMPRESSED: <span class="vael-tok-kw">number</span>;</code></pre>

### POINT_CONVERSION_UNCOMPRESSED

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> POINT_CONVERSION_UNCOMPRESSED: <span class="vael-tok-kw">number</span>;</code></pre>

### POINT_CONVERSION_HYBRID

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> POINT_CONVERSION_HYBRID: <span class="vael-tok-kw">number</span>;</code></pre>

### defaultCipherList

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">const</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">export</span> <span class="vael-tok-kw">const</span> defaultCipherList: <span class="vael-tok-kw">string</span>;</code></pre>

## Default Export

### default export

<div class="vael-api-meta"><span class="vael-pill vael-pill-kind">default</span><span class="vael-pill vael-pill-since">Since v0.0.0-alpha.13</span><span class="vael-pill vael-pill-both">vjs &amp; vjs-lite</span></div>
<pre class="vael-sig"><code><span class="vael-tok-kw">const</span> _default: <a class="vael-type-link vael-type-ext" href="https://www.typescriptlang.org/docs/handbook/utility-types.html#readonlytype" target="_blank" rel="noopener">Readonly</a>&lt;{
  <span class="vael-tok-kw">readonly</span> RTLD_LAZY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RTLD_NOW: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RTLD_GLOBAL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RTLD_LOCAL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RTLD_DEEPBIND: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> E2BIG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EACCES: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EADDRINUSE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EADDRNOTAVAIL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EAFNOSUPPORT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EAGAIN: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EALREADY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EBADF: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EBADMSG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EBUSY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ECANCELED: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ECHILD: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ECONNABORTED: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ECONNREFUSED: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ECONNRESET: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EDEADLK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EDESTADDRREQ: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EDOM: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EDQUOT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EEXIST: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EFAULT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EFBIG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EHOSTUNREACH: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EIDRM: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EILSEQ: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EINPROGRESS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EINTR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EINVAL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EIO: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EISCONN: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EISDIR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ELOOP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EMFILE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EMLINK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EMSGSIZE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EMULTIHOP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENAMETOOLONG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENETDOWN: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENETRESET: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENETUNREACH: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENFILE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOBUFS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENODATA: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENODEV: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOENT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOEXEC: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOLCK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOLINK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOMEM: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOMSG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOPROTOOPT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOSPC: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOSR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOSTR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOSYS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOTCONN: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOTDIR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOTEMPTY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOTSOCK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOTSUP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENOTTY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENXIO: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EOPNOTSUPP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EOVERFLOW: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EPERM: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EPIPE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EPROTO: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EPROTONOSUPPORT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EPROTOTYPE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ERANGE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EROFS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ESPIPE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ESRCH: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ESTALE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ETIME: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ETIMEDOUT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ETXTBSY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EWOULDBLOCK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> EXDEV: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> PRIORITY_LOW: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> PRIORITY_BELOW_NORMAL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> PRIORITY_NORMAL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> PRIORITY_ABOVE_NORMAL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> PRIORITY_HIGH: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> PRIORITY_HIGHEST: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGHUP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGINT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGQUIT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGILL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGTRAP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGABRT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGIOT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGBUS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGFPE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGKILL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGUSR1: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGSEGV: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGUSR2: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGPIPE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGALRM: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGTERM: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGCHLD: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGSTKFLT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGCONT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGSTOP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGTSTP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGTTIN: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGTTOU: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGURG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGXCPU: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGXFSZ: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGVTALRM: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGPROF: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGWINCH: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGIO: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGPOLL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGPWR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SIGSYS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_SYMLINK_DIR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_SYMLINK_JUNCTION: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_RDONLY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_WRONLY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_RDWR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_DIRENT_UNKNOWN: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_DIRENT_FILE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_DIRENT_DIR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_DIRENT_LINK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_DIRENT_FIFO: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_DIRENT_SOCKET: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_DIRENT_CHAR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_DIRENT_BLOCK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IFMT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IFREG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IFDIR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IFCHR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IFBLK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IFIFO: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IFLNK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IFSOCK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_CREAT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_EXCL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_O_FILEMAP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_O_TEMPORARY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_O_SHORT_LIVED: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_O_SEQUENTIAL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_O_RANDOM: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_NOCTTY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_TRUNC: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_APPEND: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_DIRECTORY: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_NOATIME: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_NOFOLLOW: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_SYNC: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_DSYNC: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_DIRECT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> O_NONBLOCK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IRWXU: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IRUSR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IWUSR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IXUSR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IRWXG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IRGRP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IWGRP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IXGRP: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IRWXO: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IROTH: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IWOTH: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> S_IXOTH: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> F_OK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> R_OK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> W_OK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> X_OK: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_COPYFILE_EXCL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> COPYFILE_EXCL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_COPYFILE_FICLONE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> COPYFILE_FICLONE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> UV_FS_COPYFILE_FICLONE_FORCE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> COPYFILE_FICLONE_FORCE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> OPENSSL_VERSION_NUMBER: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_ALL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_ALLOW_NO_DHE_KEX: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_ALLOW_UNSAFE_LEGACY_RENEGOTIATION: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_CIPHER_SERVER_PREFERENCE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_CISCO_ANYCONNECT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_COOKIE_EXCHANGE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_CRYPTOPRO_TLSEXT_BUG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_DONT_INSERT_EMPTY_FRAGMENTS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_LEGACY_SERVER_CONNECT: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_COMPRESSION: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_ENCRYPT_THEN_MAC: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_QUERY_MTU: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_RENEGOTIATION: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_SESSION_RESUMPTION_ON_RENEGOTIATION: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_SSLv2: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_SSLv3: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_TICKET: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_TLSv1: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_TLSv1_1: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_TLSv1_2: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_NO_TLSv1_3: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_PRIORITIZE_CHACHA: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> SSL_OP_TLS_ROLLBACK_BUG: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_RSA: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_DSA: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_DH: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_RAND: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_EC: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_CIPHERS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_DIGESTS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_PKEY_METHS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_PKEY_ASN1_METHS: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_ALL: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> ENGINE_METHOD_NONE: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> DH_CHECK_P_NOT_SAFE_PRIME: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> DH_CHECK_P_NOT_PRIME: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> DH_UNABLE_TO_CHECK_GENERATOR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> DH_NOT_SUITABLE_GENERATOR: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RSA_PKCS1_PADDING: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RSA_SSLV23_PADDING: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RSA_NO_PADDING: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RSA_PKCS1_OAEP_PADDING: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RSA_X931_PADDING: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RSA_PKCS1_PSS_PADDING: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RSA_PSS_SALTLEN_DIGEST: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RSA_PSS_SALTLEN_MAX_SIGN: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> RSA_PSS_SALTLEN_AUTO: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> defaultCoreCipherList: <span class="vael-tok-kw">string</span>;
  <span class="vael-tok-kw">readonly</span> TLS1_VERSION: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> TLS1_1_VERSION: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> TLS1_2_VERSION: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> TLS1_3_VERSION: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> POINT_CONVERSION_COMPRESSED: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> POINT_CONVERSION_UNCOMPRESSED: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> POINT_CONVERSION_HYBRID: <span class="vael-tok-kw">number</span>;
  <span class="vael-tok-kw">readonly</span> defaultCipherList: <span class="vael-tok-kw">string</span>;
}&gt;;
<span class="vael-tok-kw">export</span> <span class="vael-tok-kw">default</span> _default;</code></pre>

Default export of the merged constants object. The runtime object is
frozen, so every property is `readonly` (NCONST-12).

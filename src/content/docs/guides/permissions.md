---
title: Permissions
description: Deny-by-default runtime permissions for vjs and vjs-lite — all seven domains (fs, env, net, run, ffi, native, sys), --allow-*/--deny-* flags and selectors, VAELJS_* environment variables, vael.jsonc permissions, --policy scripts, and the Vael.permissions runtime API.
---

Both **`vjs`** and **`vjs-lite`** gate ambient host effects behind a
**deny-by-default** permission policy. Reading a file, looking up an
environment variable, opening a socket, spawning a process, or loading FFI /
native code is allowed only when a rule grants that exact effect — and a
matching **deny always wins**, no matter which layer (CLI flag, environment
variable, `vael.jsonc`, or a revocation) the deny came from.

:::caution[Trusted your own code today?]
With no permission flags at all you get the baseline described below, not
unrestricted access. Anything beyond printing to the console and reading the
entry file needs an explicit grant — most commonly `--allow-all` for your own
trusted scripts. See [Recipes](#recipes).
:::

## The deny-by-default baseline

With no `--allow-*` / `--deny-*` flags, no `--only-explicit`, no `VAELJS_*`
permission variables, and no `permissions` block in `vael.jsonc`, the runtime
grants exactly two things:

| Grant | Rule | Why |
| --- | --- | --- |
| Console output | `--allow-sys=stdout,stderr@resource:stdio` | So `console.*` works. |
| Read the entry script | `--allow-fs=read@path:<canonical entry file>` | So the file you named on the command line can load. |

Everything else is denied: a dynamic `import()` or `fs` read of any other
file, any environment lookup, any network use, and every subprocess needs its
own grant. A denied effect throws with code `VAEL_PERMISSION_DENIED` (on the
`node:*` surface the same denial surfaces as `ERR_ACCESS_DENIED`).

When you *do* pass scoped grants — `--allow-env=read@key:APP_X`, say — the
baseline is composed underneath them, so console output and entry-file reads
keep working. An explicit `--deny-sys=stdout,stderr`, `--deny-fs`, or
`--deny-all` still vetoes the matching baseline grant (that is how you
silence a script completely). The one exception is a purely unconditional
`--allow-all` composition without a policy script, which keeps the sealed
fast path and skips the baseline. `--only-explicit` also keeps this baseline
underneath your flags unless you deny it explicitly.

Package commands are **not** runtime runs and reject runtime permission
flags outright (exit `2`): `add`, `install`, `remove`, `outdated`, `audit`,
`dedupe`, `prune`, `link`, `unlink`, `types`, `tasks`, `lsp`, and `db`. Their
network use is governed by `--offline` / `--frozen-lockfile`, not by `net`
permissions — e.g. `vjs add zod` works with no permission flags at all. (There
is no `update` subcommand; edit the manifest with `add`/`remove`, then run
`install`.)

## Rules: domains, verbs, selectors

A permission rule has three parts:

```
--allow-<domain>=<verb>[,<verb>...]@<selector-kind>:<payload>
--deny-<domain>=<verb>[,<verb>...]@<selector-kind>:<payload>
```

- The bare form `--allow-<domain>` (no `=`) grants **every verb** in that
  domain for **every target**. `--allow-net` is the shorthand people reach
  for; `--allow-all` is the same idea across all seven domains.
- `=<verb>[,<verb>...]` narrows to specific verbs, or `=*` for all verbs in
  the domain. A selector (`@...`) requires the `=verbs` part — `--allow-fs@tree:./x`
  is a syntax error.
- The first `@` starts the selector; later `@`, `:`, `,`, and `=` characters
  belong to the payload.
- Flags repeat freely: `--allow-env=read@key:A --allow-env=read@key:B`.
- Relative filesystem/addon payloads resolve against the current working
  directory (for `vael.jsonc` rules, against the manifest's directory).
- Invalid flags fail at startup with exit `2` (`invalid permission flag ...`),
  including unknown domains/verbs, duplicate verbs, and selector kinds that
  don't fit the verb (see the compatibility notes below).
- `env` has one shorthand: granting or denying `env` **read** automatically
  includes **list** (`--allow-env=read@key:FOO` also permits enumerating
  names). The same expansion applies to revocations at runtime.

The seven domains, their verbs, and their selector kinds:

### `fs` — filesystem

Verbs: `read`, `list`, `write`, `remove`, `metadata`, `link`, `watch`.

Selector kinds:

| Selector | Meaning |
| --- | --- |
| `path:<p>` | One exact host file (`--allow-fs=read@path:./config.json`). |
| `tree:<p>` | A host directory and everything under it by path component. |
| `vpath:<p>` | One exact absolute virtual-FS path. |
| `vtree:<p>` | A virtual-FS directory tree. |
| `npm:<id>` | One exact canonical npm virtual package-file ID. |
| `npm-tree:<id>` | An npm package subtree. |

```sh
vjs --allow-fs=read@tree:./data --allow-fs=write@tree:./out app.vts
vjs --deny-fs=write,remove@tree:./data app.vts     # readable, never mutated
vjs --allow-fs=read@path:./config.json app.vts
```

### `env` — environment variables

Verbs: `read` (plus automatic `list`), `list`, `write`, `remove`.

Selector kinds: `key:<NAME>` (exact name; literal `*` is allowed in a key)
and `glob:<pattern>` (anchored glob: `*` = zero or more characters, `?` =
exactly one; max 256 characters). On Windows, key/glob matching is ASCII
case-insensitive.

```sh
vjs --allow-env=read@key:APP_MODE app.vts
vjs --allow-env=read@glob:APP_* app.vts              # APP_MODE, APP_TOKEN, ...
vjs --allow-env=read@glob:APP_* --deny-env=read@key:APP_TOKEN app.vts
```

Note the last example: the deny wins over the glob grant, so `APP_TOKEN` is
denied even though `APP_*` matches it.

### `net` — network

Verbs: `dns`, `connect`, `listen`, `accept`, `send`, `receive`, `ipc`.

Selector kinds, with the verbs each kind is compatible with:

| Selector | Meaning | Verbs |
| --- | --- | --- |
| `name:<host-or-*.suffix-or-IP>` | DNS question owner (exact name, one-label `*.example.com` wildcard, or bracketed/unbracketed IP) | `dns` only |
| `host:<name-or-IP>[:<port>]` | Logical endpoint, optionally pinned to a port (`api.example.com:443`) | `connect`, `listen`, `accept`, `send`, `receive` |
| `cidr:<network>/<prefix>` | CIDR range with no port (`10.0.0.0/8`) | `connect`, `listen`, `accept`, `send`, `receive` |
| `ipc:<absolute-path-or-pipe>` | Local Unix socket / Windows named pipe (`ipc:/tmp/app.sock`, `ipc:\\.\pipe\app`) | `ipc` only |

Port `0` is accepted only on pure `listen`/`accept` rules (ephemeral bind).

```sh
vjs --allow-net=dns@name:api.example.com \
    --allow-net=connect@host:api.example.com:443 \
    --allow-net=connect@host:*.internal.example.com app.vts
vjs --allow-net=send,receive@cidr:10.0.0.0/8 app.vts     # UDP to a private range
vjs --deny-net=connect@cidr:169.254.0.0/16 app.vts       # block link-local / cloud-metadata style ranges
```

### `run` — processes and workers

Verbs: `spawn`, `shell`, `kill`, `worker`.

Selector kinds, matched against the resolved target:

| Selector | Meaning | Verbs |
| --- | --- | --- |
| `bin:<absolute-path>` | Resolved executable path (absolute) | `spawn`, `shell` |
| `pid:<n>` | Positive process ID | `kill` only |
| `entry:<kind>` | Worker entry kind: `file`, `file-url`, `data`, `eval`, `remote`, `npm` | `worker` only |

```sh
vjs --allow-run=spawn@bin:/usr/bin/git app.vts
vjs --allow-run=worker@entry:file app.vts
vjs --allow-run=kill@pid:4242 app.vts
```

### `ffi` — foreign-function interface

Verbs: `open`, `symbol`, `call`, `callback`, `memory`.

Selector kinds: `lib:<absolute-path>` (a verified library image; valid for
`open`/`symbol`/`call`) and `image:self` / `image:raw` (the current process
image / unscoped raw memory; `callback` and `memory` require `image:raw`,
while `open`/`symbol`/`call` accept any FFI selector).

```sh
vjs --allow-ffi=open,symbol,call@lib:/usr/lib/libsqlite3.so app.vts
vjs --allow-ffi=memory@image:raw app.vts
```

### `native` — Node-API addons

One verb: `load`. One selector kind: `addon:<path>.node` (the file name must
end in `.node`).

```sh
vjs --allow-native=load@addon:./addons/fast.node app.vts
```

The exact bare spelling `--allow-native` is a separate host switch (see
[`--allow-all`](#--allow-all----deny-all) below), and the scoped
`--allow-native=...` form also flips that host switch. `vjs-lite` cannot load
native addons at all (`ERR_NATIVE_UNSUPPORTED_ENGINE`).

### `sys` — system resources and host exports

Verbs: `read`, `write`, `control`, `stdin`, `stdout`, `stderr`, `vm`, `host`.

Selector kinds:

| Selector | Meaning | Verbs |
| --- | --- | --- |
| `resource:<name>` | A registered system resource (31 names, below) | `read`/`write`/`control` for any resource; `stdin`/`stdout`/`stderr` only for `resource:stdio`; `vm` only for `resource:context` / `resource:eval` |
| `op:<specifier>#<export>` | A registered host-module export, e.g. `op:vael:host/example#ping` | `host` only |

`resource:` names: `cwd`, `identity`, `hostname`, `release`, `dirs`, `cpu`,
`memory`, `interfaces`, `process`, `process-args`, `exec-path`, `limits`,
`umask`, `tty`, `signals`, `user`, `accounts`, `mounts`, `jails`, `service`,
`scheduler`, `registry`, `keyring`, `agent`, `heap`, `telemetry`, `sea`,
`shared-env`, `stdio`, `context`, `eval`.

```sh
vjs --allow-sys=read@resource:release app.vts   # unknown resource names are a startup error
vjs --allow-sys=stdin@resource:stdio app.vts
vjs --deny-sys=stdout,stderr@resource:stdio app.vts   # silence console output
```

### All flags at a glance

For every domain `<d>` in `fs env net run ffi native sys` there are two
families, each repeatable and composable with the others:

```sh
--allow-<d>                              # all verbs, all targets
--allow-<d>=<verb>[,<verb>|*]            # chosen verbs, all targets
--allow-<d>=<verb>[,<verb>]@<sel>        # chosen verbs, one selector
--deny-<d>  /  --deny-<d>=...            # vetoes; always win
--allow-all  /  --deny-all               # every domain at once
--only-explicit                          # ignore env + manifest layers
--policy=<file>                          # isolated policy VM script
```

## `--allow-all` / `--deny-all`

`--allow-all` grants every domain, every verb, every target. It is the right
choice for your *own* trusted scripts:

```sh
vjs --allow-all ./my-tool.vts
vjs MY_VAR=test --allow-all -e "import { get } from 'vael:os/env'; console.log(get('MY_VAR'));"
```

`--allow-all` does **not** lift three independent host switches, which stay
separately gated on purpose:

| Switch | Gates | Still needs |
| --- | --- | --- |
| `--allow-native` (bare) | Loading trusted local `.node` addons (`vjs` only) | The bare flag itself |
| `--allow-remote` | `https:`, `gh:`/`github:`, `jsr:`, and network `npm:` module fetches | The flag, or `VAELJS_ALLOW_REMOTE=1` |
| `--allow-scripts` | Lifecycle-script planning for packages | The flag (`--deny-lifecycle-scripts` rejects any reachable script) |

`--deny-all` is the absolute veto: it wins over every allow from every layer,
including the baseline and a manifest `allow`. Combined layers still keep
their denies, so `--allow-all --deny-net=connect@host:169.254.169.254` grants
everything except that one connection — a modelling pattern worth using
even for trusted code.

## Precedence & composition

**Denies always win.** There is no "last flag wins" between an allow and a
deny: if any matching deny exists in any layer, the effect is denied.
Allows from different sources union together; manifest allows may intersect
them (below).

Sources, in composition order:

1. **CLI flags** — `--allow-*` / `--deny-*` / `--allow-all` / `--deny-all`.
2. **`VAELJS_*` environment variables** — unioned with the CLI layer.
3. **`vael.jsonc` `permissions`** — for local project runs (remote entry
   URLs skip the manifest layers entirely).
4. **The baseline** — console stdio + entry-file read, composed underneath
   (except on the unconditional `--allow-all` fast path), still vetoable by
   any deny above.

`--only-explicit` discards layers 2 and 3 entirely — environment variables
and manifest blocks are ignored, and `VAELJS_POLICY` is ignored (an explicit
CLI `--policy` is retained). Use it in CI when a developer's shell environment
must not widen (or narrow) the run:

```sh
vjs --only-explicit --allow-env=read@key:APP_MODE --allow-fs=read@tree:./data app.vts
```

### `VAELJS_*` percentage environment variables

The environment mirrors the flags:

| Variable | Value grammar |
| --- | --- |
| `VAELJS_ALLOW_ALL` / `VAELJS_DENY_ALL` | `1`/`true` = on; `0`/`false`/empty = ignored; anything else is a startup error. |
| `VAELJS_ALLOW_<DOMAIN>` / `VAELJS_DENY_<DOMAIN>` (`FS ENV NET RUN FFI NATIVE SYS`) | Empty/`0`/`false` ignored; `1`/`true` = bare `--allow-<domain>`; otherwise `;`- or newline-separated rule bodies in the flag grammar after `=`, e.g. `read@key:FOO;write@key:BAR`. |
| `VAELJS_PERMISSIONS` | Whitespace/newline-separated *complete* flags: `--allow-env=read@key:FOO --deny-net`. |
| `VAELJS_POLICY` | Path to a policy script (see below); a CLI `--policy` overrides it entirely. |

```sh
VAELJS_ALLOW_ENV='read@key:APP_MODE' vjs app.vts
VAELJS_ALLOW_ALL=1 vjs app.vts
VAELJS_PERMISSIONS='--allow-fs=read@tree:./data --deny-fs=write@tree:./data' vjs app.vts
VAELJS_ALLOW_NET='connect@host:api.example.com:443;dns@name:api.example.com' vjs app.vts
```

Edge cases: duplicate recognized keys fail closed; on Windows the key
matching is ASCII case-insensitive. An explicit CLI `--policy` overrides
`VAELJS_POLICY` *before* validation, so even a non-UTF-8 overridden value
cannot fail startup. Recognized permission variables with non-UTF-8 values
are startup errors.

## `vael.jsonc` `permissions`

A manifest may declare a strict `permissions` block — an object with optional
`allow` and `deny` arrays. Each rule is an object with a required `domain`,
optional `verbs` (array of verb names for that domain; omitted = all verbs
in the domain), and optional `target` (one selector such as `tree:./data`;
omitted = any target). Unknown keys anywhere in the block are rejected.

```jsonc
{
  "name": "@acme/report-tool",
  "version": "1.0.0",
  "permissions": {
    "allow": [
      { "domain": "env", "verbs": ["read"], "target": "glob:APP_*" },
      { "domain": "fs", "verbs": ["read"], "target": "tree:./data" },
      { "domain": "fs", "verbs": ["write"], "target": "tree:./out" },
      { "domain": "net", "verbs": ["dns"], "target": "name:api.example.com" },
      { "domain": "net", "verbs": ["connect"], "target": "host:api.example.com:443" }
    ],
    "deny": [
      { "domain": "env", "verbs": ["read"], "target": "key:APP_TOKEN" },
      { "domain": "run" },
      { "domain": "ffi" }
    ]
  }
}
```

With that manifest committed, a plain `vjs app.vts` in the project runs with
exactly those rights, no flags needed. How manifest allows combine with
launcher grants:

- **Omitted `allow`** — no ceiling and no grants; only the manifest `deny`
  rules apply.
- **Explicit `"allow": []`** — an explicit cap of *none*: everything is
  denied (apart from the vetoable baseline). This is the lockdown spelling.
- **No explicit launcher allow** (no CLI `--allow-*`, `VAELJS_ALLOW_*`, or
  `--allow-all`; pure-deny launcher layers don't count) — manifest allows
  **grant**, which is the plain local-project case above.
- **Explicit launcher allow present** — manifest allows become a ceiling the
  launcher grants are intersected with; they can narrow but never widen what
  you passed on the command line.
- **Workspaces** — every manifest layer intersects: a workspace member can
  never widen the root manifest's ceiling.
- Manifest `deny` rules always veto, from every layer.
- The manifest may **deny** `native` but may not **grant** it — a manifest
  `allow` entry for `native` is rejected at parse time.
- `--only-explicit` and remote entry URLs skip manifest permissions
  entirely; relative selectors resolve against the declaring manifest's
  directory.

See also [vael.jsonc & Workspaces](/cli/vael-jsonc/#permissions).

## `--policy=<file>` / `VAELJS_POLICY`: the isolated policy VM

For logic too conditional for static rules, pass a trusted JavaScript policy
script. It runs once, at startup, in a separate **isolated policy VM** (never
in the guest realm, so guest prototype tampering cannot reach it), and
registers authorizers on `Vael.permissions.on(...)` / `once(...)`. After
startup the policy VM locks its listener membership and guest code starts
locked.

```sh
vjs --allow-env=read@glob:* --policy=./policy.js app.vts
VAELJS_POLICY=./policy.js vjs --allow-env=read@glob:* app.vts
```

```js
// policy.js — trusted, runs in the isolated policy VM
Vael.permissions.on("env:read", (info) => {
  if (info.key === "APP_MODE") return true;
  if (info.key.startsWith("APP_")) return true;
  return { allow: false, reason: "policy: env key not allowed" };
});

Vael.permissions.on("net:connect", async (info) => {
  if (info.host === "api.example.com" && info.port === 443) return true;
  return false;
}, { async: true });

Vael.permissions.on("*", (info) => {
  // audit observer: logging only, never decides
}, { mode: "audit" });

Vael.permissions.lock();
```

An authorizer returns `true` / `{ allow: true }` to allow, or `false` /
`{ allow: false, reason }` to deny. Contract details worth knowing:

- **JS authorizers can only narrow.** They cannot grant what the static
  policy denies — grant the static rights with flags/`vael.jsonc` first,
  then use the policy script to carve out exceptions. Static `--deny-*`
  rules and Rust hook vetoes always win over JS votes.
- **Fail closed:** a throwing, `undefined`-returning, or otherwise invalid
  authorizer denies the effect.
- `once(...)` fires for exactly one matching event, then denies.
  `sub.dispose()` unsubscribes.
- `--policy` requires the `=<file>` form, may be given only once, and the
  file is capped at **256 KiB**. A CLI `--policy` overrides `VAELJS_POLICY`
  entirely; `--only-explicit` drops `VAELJS_POLICY` but keeps a CLI
  `--policy`. Combining a policy script with an unconditional `--allow-all`
  builds an unsealed engine so the policy VM can attach.
- Policy scripts are unsupported on `wasm32-unknown-unknown` builds (typed
  startup error, never silently ignored).

## Runtime API: `Vael.permissions`

Guest code sees a frozen facade on the `Vael` global. Descriptors are
`{ domain, verb?, target? }` objects using the same domains, verbs, and
selector spellings as the flags. Querying is side-effect free; revoking
narrows *this runtime subtree* (a parent revocation narrows live workers
immediately, and children can never widen rights).

| Member | Behavior |
| --- | --- |
| `query(descriptor)` | Async query → `Promise<VaelPermissionStatus>`. |
| `querySync(descriptor)` | Synchronous query → frozen `VaelPermissionStatus`. |
| `status(descriptor)` | Alias for `querySync`. |
| `revoke(descriptor)` | Async revoke → status; applied synchronously before the promise settles. |
| `revokeSync(descriptor)` | Revoke now, narrowing this subtree (`env:read` revocation also revokes `env:list`). |
| `on(event, fn, options?)` / `once(event, fn, options?)` | Register an authorizer for a `domain:verb` event or `"*"`; guest runtimes start locked, so these throw `VAEL_PERMISSIONS_LOCKED`. Intended for the policy VM. |
| `lock()` | Freeze listener membership (idempotent). |
| `seal()` | Freeze listener membership *and* revocation (idempotent). |
| `isLocked()` / `isSealed()` | Report the two flags. |

A status snapshot is a fresh, deeply frozen object on every call — never a
live view:

```ts
interface VaelPermissionStatus {
  readonly descriptor: VaelPermissionDescriptor; // normalized echo of the query
  readonly state: "granted" | "denied" | "conditional";
  readonly locked: boolean;
  readonly sealed: boolean;
  readonly revision: string;
}
```

Invalid descriptors (wrong types, unknown domain/verb, extra keys, getters,
proxies) throw `TypeError` synchronously from the `*Sync` methods and reject
from the async ones. There is deliberately **no `request()` method** —
permissions are decided before the run, not negotiated at runtime.

```ts
// check before you act
const st = Vael.permissions.querySync({ domain: "env", verb: "read", target: "key:APP_MODE" });
if (st.state !== "granted") throw new Error(`APP_MODE not granted (${st.state})`);

const net = await Vael.permissions.query({ domain: "net", verb: "connect", target: "host:api.example.com:443" });
console.log(net.state); // "granted" | "denied" | "conditional"

// narrow at runtime once a phase of the program is done
Vael.permissions.revokeSync({ domain: "env", verb: "read", target: "key:APP_TOKEN" });
Vael.permissions.revokeSync({ domain: "fs", verb: "write", target: "tree:./out" });

// sealed fast path (--allow-all): revoke is refused
try {
  Vael.permissions.revokeSync({ domain: "env", verb: "read" });
} catch (e) {
  // e.code === "VAEL_PERMISSIONS_SEALED" under --allow-all
}
```

```ts
// what scoped runs look like
Vael.permissions.isLocked(); // true — guest code starts locked
Vael.permissions.isSealed(); // false under scoped flags, true under --allow-all
Vael.permissions.on("env:read", () => true); // throws VAEL_PERMISSIONS_LOCKED
```

## Recipes

### A web app

```sh
# serve on :8080, read ./public, call one API host, nothing else
vjs --allow-net=dns@name:api.example.com \
    --allow-net=connect@host:api.example.com:443 \
    --allow-net=listen,accept@host:0.0.0.0:8080 \
    --allow-fs=read@tree:./public \
    --allow-env=read@glob:APP_* \
    --deny-run --deny-ffi \
    ./server.vts
```

### `vjs test`

Each test file runs in a fresh runtime under the same policy rules. Scope the
test process to what the suite touches (fixtures in a temp dir, the env keys
under test) instead of `--allow-all`:

```sh
vjs test --allow-env=read@glob:APP_* \
         --allow-fs=read@tree:./tests \
         --allow-fs=write@tree:/tmp/app-test-fixtures \
         "tests/**/*.test.vts"
```

(Verified pattern: `vjs-lite test --allow-env=read@key:APP_X t.test.js` runs
the suite green with the baseline providing stdio + entry-file reads.)

### Untrusted scripts

Deny by default plus a policy script that vets every interesting effect:

```sh
vjs --only-explicit \
    --allow-env=read@glob:PUBLIC_* \
    --allow-fs=read@tree:./input \
    --policy=./policy.js \
    ./untrusted.vts
```

The guest still gets console output and its own entry file via the baseline —
deny those too if the script must be completely silent or file-blind:
`--deny-sys=stdout,stderr` and `--deny-fs=read@path:<entry>`.

### CI lockdown

Pin the exact rights in the pipeline, ignore whatever the developer shell or
repo manifest says, and let denies trim the baseline:

```sh
vjs --only-explicit \
    --allow-env=read@key:CI_APP_MODE \
    --allow-fs=read@tree:./src --allow-fs=read@tree:./data \
    --allow-fs=write@tree:./dist \
    --deny-run --deny-ffi \
    --deny-net \
    ./build.vts
```

Commit the same shape as a `vael.jsonc` `permissions` block for local runs;
CI's `--only-explicit` overrides it with the pipeline's own ceiling.

## Limits

Bounds enforced at parse/startup (failures are exit `2`):

| Bound | Value |
| --- | --- |
| Expanded rules per layer | 1,024 |
| Selector text | 4,096 bytes |
| Rule text per layer (and env-var aggregate) | 256 KiB |
| Env glob pattern | 256 Unicode scalars |
| Policy script file | 256 KiB |
| Runtime revocations per engine | 1,024 |

See also [Commands & Flags](/cli/commands/#permissions) and
[CA Certificates](/guides/ca-certificates/) for the TLS root stores that
network permissions do not replace.

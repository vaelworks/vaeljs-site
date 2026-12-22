---
title: Commands & Flags
description: Exact CLI reference for vjs and vjs-lite subcommands (run, eval, add, install, remove, outdated, audit, dedupe, prune, link, unlink, tasks, test, types, repl, lsp, and vjs db migrate), flags including --node-globals, --env-file, import attributes, environment variables, secret hygiene, exit codes, and argv[0] behavior.
---

Both **`vjs`** and **`vjs-lite`** execute ECMAScript modules (`.js`, `.mjs`, `.vjs`, extensionless) and erasable TypeScript (`.ts`, `.mts`, `.vts`), evaluate inline code, add and install packages, run `vaeljs.jsonc` / `vaeljs.json` / `vael.jsonc` / `vael.json` / `package.json` tasks, run isolated test suites, emit `.d.ts` declarations, and start an interactive REPL with `repl` (also with no arguments on a terminal). Since `v0.0.0-alpha.13`, both also support ES2025 `import ... with { type: "json" | "text" | "bytes" }` and opt-in Node globals via `--node-globals`. `.vjs` and `.vts` are unconditionally ESM. `.d.vts` is rejected. `vjs` also provides the **`lsp`** Language Server Protocol subcommand and **`db migrate`** SQL migration CLI. `vjs-lite` reserves `lsp` and `db` and exits `2` if you invoke them.

## Subcommands

### Run a Module

```sh
vjs [KEY=VALUE...] [options] <file-or-url> [args...]
vjs-lite [KEY=VALUE...] [options] <file-or-url> [args...]
```

- Arguments after `<file-or-url>` are forwarded literally to the script (`process.argv` / `vael:os/proc`) instead of being parsed as CLI flags (`v0.0.0-alpha.16`+).
- Use `--` before a filename that starts with `-` (e.g., `vjs -- -script.ts`). A `KEY=VALUE` token after `--` is a filename, not an assignment.
- `vjs` treats `https://`, `http://`, `gh:`, and `github:` inputs as URLs; `vjs-lite` treats `https://`, `http://`, `gh:`, `github:`, and `jsr:` inputs as URLs (gated by `--allow-remote` or `VAELJS_ALLOW_REMOTE`, with plaintext `http://` always rejected by the loader). Package-form `github:` / `gh:` (no file path) is not a URL. It is an `add` specifier. See [npm & Remote Loading](/cli/npm-and-remote/).
- A token that is a reserved subcommand (`test`, `types`, `tasks`, `add`, `a`, `install`, `i`, `remove`, `rm`, `outdated`, `audit`, `dedupe`, `prune`, `link`, `unlink`, `repl`, `lsp`, `db`) is never a file. Run a file of that name with `vjs -- <file>` or `vjs ./<file>`. There is no `update` subcommand; use `install` to cache declared dependencies, or `add`/`remove`/`dedupe` to change `vael.lock`.
- An existing regular file beats a task of the same name. A path-shaped token (`/`, `\`, a leading `.`, or a `.js` / `.mjs` / `.vjs` / `.ts` / `.mts` / `.vts` suffix) never consults the task map.
- Calling `vjs` or `vjs-lite` with no arguments starts the interactive REPL on a terminal, and prints an error and exits with code `2` when not connected to a terminal.

#### Import attributes (`with { type }`)

```ts
import config from "./app.json" with { type: "json" };
import page from "./page.html" with { type: "text" };
import icon from "./icon.bin" with { type: "bytes" };
```

- `type: "json"` is the **only** way to import JSON, and the parsed value is the default export. A `.json` file without the attribute fails with `ERR_IMPORT_ATTRIBUTE_MISSING`; JSON is never executed as script.
- `type: "text"` yields a UTF-8 string default export. `type: "bytes"` yields a `Uint8Array` default export and does not require UTF-8.
- `type` is the only accepted key; `json`, `text`, and `bytes` are the only accepted values (case-sensitive). Unknown keys or values fail with `ERR_IMPORT_ATTRIBUTE_UNSUPPORTED`, and a type that contradicts the file is `ERR_IMPORT_ATTRIBUTE_TYPE_INCOMPATIBLE`.
- The same rules apply to local files, `npm:` packages, remote/locked `https:` / `jsr:` / `github:` modules, and `virtual-fs`. Each body is capped at 16 MiB. Static imports, re-exports, and dynamic `import(..., { with: ... })` behave identically.

#### Opt-in Node globals & project `compat`

Since `v0.0.0-alpha.14`, Web/WinterCG globals (including streaming WHATWG `fetch`, WebCrypto, Web Streams, URLs, text encoders, timers, and `structuredClone`) are enabled by default on both native engines. `--node-globals` adds only `global`, `process`, `Buffer`, `setImmediate`, and `clearImmediate`; these five remain off by default. `--no-node-globals` leaves Web globals enabled.

Since `v0.0.0-alpha.16`, disabling Node compatibility (`--no-node-compat`) disables `node:*` modules, Node globals, npm CommonJS, and the additional WinterCG globals, while native `TextEncoder`, `TextDecoder`, WHATWG `URL`/`URLSearchParams` (`v0.0.0-alpha.18`+), and a WebCrypto subset (random values, UUIDs, SHA-2 digests, and raw HMAC import/sign/verify) stay available (QuickJS requires `vael-crypto` or `node-compat` for WebCrypto). `vaeljs.jsonc` / `vaeljs.json` / `vael.jsonc` / `vael.json` `"compat"` defaults (`nodeCompat`, `nodeGlobals`, `npmCjs`) are overridden by `VAELJS_NODE_GLOBALS` and CLI flags; `--no-config` skips manifest discovery. See [Globals](/modules/globals/) and the [Node.js Compatibility Matrix](/architecture/node-compat-matrix/#opt-in-node-globals).

### Inline code (`-e` / `--eval`)

```sh
vjs [KEY=VALUE...] [options] -e <code>
vjs [KEY=VALUE...] [options] --eval <code>
vjs [KEY=VALUE...] [options] --eval=<code>
```

```sh
vjs MY_VAR=test --allow-env=read@key:MY_VAR -e "import { get } from 'vael:os/env'; console.log(get('MY_VAR'));"
vjs-lite MY_VAR=test --allow-env=read@key:MY_VAR -e "import { get } from 'vael:os/env'; console.log(get('MY_VAR'));"
# prints: test
```

The inline assignment sets the variable, but deny-by-default still requires a grant to read it back with `vael:os/env`: without `--allow-env=read@key:MY_VAR` (or `--allow-all` for trusted code) both engines fail with `Permission denied: env:read`.

- The code is loaded as `[eval].vts` in the working directory, so erasable TypeScript annotations run. Relative imports and manifest (`vaeljs.jsonc` / `vaeljs.json` / `vael.jsonc` / `vael.json`) / `package.json` discovery start there.
- `-e` / `--eval` may appear once. A missing value, a second eval, or a non-UTF-8 value exits `2` (`` `-e`/`--eval` requires code ``, `` `-e`/`--eval` cannot be specified more than once ``, or `--eval code must be valid UTF-8`).
- Eval cannot be combined with a file, URL, or subcommand (`` `-e`/`--eval` cannot be combined with a file, URL, or subcommand ``).

### Inline `KEY=VALUE`

A leading token whose key matches `[A-Za-z_][A-Za-z0-9_]*` and that contains `=` is an environment assignment, not a filename. The value is everything after the first `=` and may be empty. A later assignment of the same key wins. NUL in the value is rejected without echoing it (`environment variable values must not contain NUL bytes`).

Assignments may sit among leading options, before a file, before `-e`, or before a subcommand (`vjs --no-config MY_VAR=hello -e "1"` and `vjs MY_VAR=hello ./script.vjs` both apply). Leading `KEY=VALUE` is applied for file execution, `-e`/`--eval`, `test`, `lsp`, `db`, and task runs (`vjs tasks <name>` or shorthand). It is ignored by `add`, `install`, bare `tasks`, `--help`, and `--version`. `types` rejects the assignment and exits `2`, except `types --help`, which ignores it. `db` help pages also ignore assignments and do not change the process environment. `vjs tasks KEY=VALUE` with no task name exits `2` (`KEY=VALUE requires a task name`).

#### Env files (`--env-file` / `--env-file-if-exists`)

```sh
vjs --env-file ./.env ./script.vts
vjs --env-file=./.env.secret? ./script.vts          # trailing ? makes the file optional
vjs --env-file-if-exists ./.env.local ./script.vts  # same, spelled out; repeatable
```

- `--env-file <path>` and `--env-file=<path>` load dotenv variables before the entry file, `-e` code, or subcommand runs. The flag is repeatable; when several files set the same key, the later file wins.
- Precedence: inline `KEY=VALUE` > existing process environment > `--env-file` files. A variable the process already has is not overwritten by an env file.
- A missing required `--env-file` exits `2` at startup. A trailing `?` on the `--env-file` path (e.g. `./.env.secret?`) makes that file optional; only one trailing `?` is stripped. `--env-file-if-exists <path>` is optional without the `?`, and keeps a trailing `?` as part of the literal filename.
- `--env-file` and `--env-file-if-exists` are startup-only prefix flags: they must appear before the file, `-e` code, or subcommand. `types` and `tasks` reject them.
- Loading a file does not grant guest access: reading a loaded variable with `vael:os/env` still needs `--allow-env=read@key:<NAME>` (or `--allow-all`). See [Permissions](/guides/permissions/).

### Add a package (`add`, alias `a`)

:::note[Both binaries (`v0.0.0-alpha.12`+)]
`vjs add` and `vjs-lite add` require a build with the `npm` feature (the default release binaries).
:::

```sh
vjs add [options] <specifier>...
vjs-lite add [options] <specifier>...
```

`add` edits one manifest and pins the result in `vael.lock` v2. It does not create `node_modules` and does not execute lifecycle scripts. `VAELJS_ALLOW_REMOTE` is ignored. Network is allowed unless `--offline` is set.

| `add` option         | Behavior                                                                                      |
|----------------------|-----------------------------------------------------------------------------------------------|
| `--config <path>`    | Edit this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, `vael.json`, or `package.json`. Any other file name is a usage error. |
| `--name <key>`       | Import-map key. Vael manifests only; rejected for `package.json`.                              |
| `--package-name <n>` | Package name when creating `vael.jsonc`. Usage error on an existing manifest.                 |
| `--dev`, `-D`        | Write `package.json` `devDependencies`. Rejected when the write target is a Vael manifest.     |
| `--no-peer`                  | Do not auto-install missing required `peerDependencies` (`v0.0.0-alpha.24`+). Auto-install is the default. |
| `--offline`                  | Resolve only from `vael.lock` and the CAS.                                                                                                              |
| `--deny-lifecycle-scripts`   | Reject any reachable lifecycle script declaration, including `prepare` (`v0.0.0-alpha.16`+).                                                            |
| `--allow-scripts[=<pkgs>]`   | Select packages for lifecycle script planning (`vael.scripts.lock`); execution remains disabled and returns unsupported (`v0.0.0-alpha.16`+).             |
| `--script-key=<64 hex>`      | Ed25519 public key for verifying detached `vael.scripts.lock` plans against existing `vael.lock` v2 pins (`v0.0.0-alpha.16`+).                          |
| `-h`, `--help`               | Print `add` help.                                                                                                                                       |

Accepted specifiers are `npm:<pkg>[@<range-or-tag>]`, `jsr:@scope/pkg[@<range>]`, and package-form `github:<owner>/<repo>[@<ref>]` / `gh:<owner>/<repo>[@<ref>]` (stored as `github:`). Since `v0.0.0-alpha.13`, a bare name is shorthand for `npm:`: `vjs add zod`, `vjs add zod@^3`, and `vjs add @scope/pkg@2` all work. A subpath, `node:`, `https:`, and `file:` are still rejected. `github:` / `gh:` packages must have a root manifest (`vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, or `vael.json`) `exports` map or `package.json` `engines.vaeljs` / `engines.vjs`. Arbitrary Node repositories are not installed. The pin is a 40-character commit SHA. Redirects stay on `codeload.github.com`.

Manifest priority, after `--config`: in each directory `vaeljs.jsonc` wins, then `vaeljs.json`, `vael.jsonc`, and `vael.json`, and `package.json` is not touched. The `.jsonc` names allow comments and trailing commas; the `.json` names are parsed and edited as strict JSON. If only `package.json` exists in the cwd, `npm:` is written there and `jsr:` / `github:` fail. An existing `vaeljs.json` or `vael.json` is edited in place and must stay valid strict JSON (no comments or trailing commas). If no manifest exists, `add` creates `vael.jsonc` in the cwd. One failed specifier rolls back the manifest write and the lockfile replace. CAS objects from the failed attempt may remain. They are content-addressed.

`--frozen-lockfile` and `--no-config` are rejected (`` `add` updates vael.lock; --frozen-lockfile is only valid on install ``, `` `add` requires a manifest target ``). `--no-npm` is rejected. At least one specifier is required.

`a` is an alias for `add` (`vjs a zod`).

### Install declared dependencies (`install`, alias `i`)

```sh
vjs install [options]
vjs-lite install [options]
```

`install` caches what the manifest already declares. It does not take package arguments, does not write the manifest, and does not prune `vael.lock`. `i` is an alias for `install` (`vjs i`).

`vjs` prints:

```text
`install` takes no package arguments.
To add a dependency, use `vjs add <specifier>`.
To cache what the manifest already declares, use `vjs install`.
```

`vjs-lite` prints:

```text
`install` takes no package arguments.
To add a dependency, use `vjs-lite add <specifier>`.
To cache what the manifest already declares, use `vjs-lite install`.
```

Help lines for both subcommands also use the running binary's name.

| `install` option    | Behavior                                                                                                             |
|---------------------|----------------------------------------------------------------------------------------------------------------------|
| `--config <path>`   | Read this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, `vael.json`, or `package.json`.                                                              |
| `--frozen-lockfile`        | Fail if `vael.lock` does not already pin every dependency. Does not write the lockfile and does not use the network.                        |
| `--no-peer`                | Do not auto-install missing required `peerDependencies` (`v0.0.0-alpha.24`+). Auto-install is the default. |
| `--offline`                | Use only `vael.lock` and the CAS. Does not write the lockfile.                                                                              |
| `--deny-lifecycle-scripts` | Reject any reachable lifecycle script declaration, including `prepare` (`v0.0.0-alpha.16`+).                                                |
| `--allow-scripts=<pkgs>`   | Select matching packages for lifecycle script planning (`vael.scripts.lock`); execution remains disabled and returns unsupported.           |
| `--script-key=<64 hex>`    | Ed25519 public key for verifying detached `vael.scripts.lock` plans against existing `vael.lock` v2 pins (`v0.0.0-alpha.16`+).              |
| `-h`, `--help`             | Print `install` help.                                                                                                                       |

`VAELJS_ALLOW_REMOTE` is ignored. Network is allowed unless `--offline` or `--frozen-lockfile` is set. A Vael workspace uses one `vael.lock` beside the workspace root manifest. `package.json` `workspaces` are not installed. Lifecycle scripts are never executed. Nothing creates `node_modules`.

After a successful `add` or `install`, a later `vjs main.ts` loads the pinned `npm:`, `jsr:`, and package-form `github:` imports from the CAS with no `--allow-remote` and no network.

### Remove a package (`remove`, alias `rm`)

```sh
vjs remove [options] <package>...
vjs-lite remove [options] <package>...
vjs rm <package>...
```

`remove` deletes packages from the manifest and rewrites `vael.lock` from what remains, so orphaned transitive dependencies and orphaned auto-installed `peerDependencies` are pruned, while peers still needed by another remaining package, or explicitly declared, are kept. Each package may be an import key or package name (`lodash`, `@scope/pkg`), an `npm:` specifier, a `jsr:` specifier, or a `github:` specifier. Nothing creates `node_modules`.

| `remove` option   | Behavior                                                                                                           |
|-------------------|--------------------------------------------------------------------------------------------------------------------|
| `--config <path>` | Edit this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, `vael.json`, or `package.json`.                                                            |
| `--offline`       | Use only `vael.lock` and the CAS.                                                                                  |
| `--no-peer`       | Do not auto-install missing required `peerDependencies` of the remaining packages.                                   |
| `-h`, `--help`    | Print `remove` help.                                                                                                 |

### Check for outdated packages (`outdated`)

```sh
vjs outdated [options]
vjs-lite outdated [options]
```

`outdated` reports only declared packages whose locked version differs from the highest version satisfying the declared range (`wanted`) or from the registry `latest` dist-tag. JSR packages are checked against JSR metadata. It writes nothing (checking, not rewriting `vael.lock`): exit `0` when every package is up to date, `1` when outdated packages exist.

| `outdated` option | Behavior                                                                                                           |
|-------------------|--------------------------------------------------------------------------------------------------------------------|
| `--config <path>` | Read this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, `vael.json`, or `package.json`.                                                            |
| `--json`          | Print a JSON array.                                                                                                  |
| `--offline`       | Use only `vael.lock` and the CAS.                                                                                    |
| `-h`, `--help`    | Print `outdated` help.                                                                                               |

### Audit locked packages (`audit`)

```sh
vjs audit [options]
vjs-lite audit [options]
```

`audit` checks locked packages for known vulnerabilities. It writes nothing. Exit `1` when any vulnerability meets or exceeds the audit level, `0` otherwise. No credentials are printed.

| `audit` option           | Behavior                                                                                              |
|--------------------------|-------------------------------------------------------------------------------------------------------|
| `--config <path>`        | Read this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, `vael.json`, or `package.json`.                                               |
| `--json`                 | Print JSON.                                                                                             |
| `--audit-level=<level>`  | Fail at or above `info`, `low`, `moderate`, `high`, or `critical` (default: `low`).                    |
| `--source=<registry\|osv>` | Advisory source. `registry` (default) POSTs locked versions to the npm registry bulk advisory endpoint; `osv` queries OSV (`VAELJS_OSV_API_URL` overrides the endpoint). |
| `-h`, `--help`           | Print `audit` help.                                                                                     |

### Dedupe locked versions (`dedupe`)

```sh
vjs dedupe [options]
vjs-lite dedupe [options]
```

`dedupe` re-resolves declarations into a fresh `vael.lock`, collapsing compatible ranges onto a single shared version and pruning unreachable lockfile entries. Unlike `outdated` and `audit`, it rewrites `vael.lock`; the manifest is not modified.

| `dedupe` option   | Behavior                                                                                                           |
|-------------------|--------------------------------------------------------------------------------------------------------------------|
| `--config <path>` | Read this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, `vael.json`, or `package.json`.                                                            |
| `--offline`       | Use only `vael.lock` and the CAS.                                                                                  |
| `--no-peer`       | Do not auto-install missing required `peerDependencies`.                                                           |
| `--dry-run`       | Report duplicates that would be removed without writing `vael.lock`.                                               |
| `-h`, `--help`    | Print `dedupe` help.                                                                                                 |

### Prune orphaned lock entries (`prune`)

```sh
vjs prune [options]
vjs-lite prune [options]
```

`prune` removes orphaned entries from `vael.lock` for the current manifest. Only `vael.lock` is rewritten; the manifest is never modified, and no network or cache access is needed (contrast `install`, which caches declared dependencies and does not prune).

| `prune` option    | Behavior                                                                                                           |
|-------------------|--------------------------------------------------------------------------------------------------------------------|
| `--config <path>` | Read this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, `vael.json`, or `package.json`.                                                            |
| `--dry-run`       | Report entries that would be pruned without writing `vael.lock`.                                                   |
| `-h`, `--help`    | Print `prune` help.                                                                                                    |

### Link a local package (`link`)

```sh
vjs link [options]              # register this directory's package
vjs link [options] <package>... # link registered packages into this project
vjs-lite link [options] [<package>...]
```

With no package arguments, `link` reads `package.json` in the working directory, validates its `name`, and registers `name -> this directory` in the global link registry. With package names, each is looked up in the registry, its entry point resolved (`exports`, else `module`, else `main`, else `index.js`), and a `file:` mapping for the bare name written into the project's manifest (`vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, or `vael.json`) `imports`, so imports execute the live local files. Nothing creates `node_modules`.

| `link` option     | Behavior                                                                                                           |
|-------------------|--------------------------------------------------------------------------------------------------------------------|
| `--config <path>` | Edit this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, or `vael.json` in the consumer project.                                                     |
| `-h`, `--help`    | Print `link` help.                                                                                                   |

### Unlink a local package (`unlink`)

```sh
vjs unlink [options]              # unregister this directory's package
vjs unlink [options] <package>... # unlink packages from this project
vjs-lite unlink [options] [<package>...]
```

With no package arguments, `unlink` reads `package.json` in the working directory, validates its `name`, and removes it from the global link registry. With package names, each mapping is removed from the project's manifest `imports`; the global registration is kept. Nothing creates `node_modules`.

| `unlink` option   | Behavior                                                                                                           |
|-------------------|--------------------------------------------------------------------------------------------------------------------|
| `--config <path>` | Edit this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, or `vael.json` in the consumer project.                                                     |
| `-h`, `--help`    | Print `unlink` help.                                                                                                   |

### Tasks (`tasks`)

```sh
vjs tasks
vjs tasks <name> [args...]
vjs tasks run <name> [args...]
vjs [KEY=VALUE...] <name> [args...]
vjs-lite tasks
```

`vjs tasks` lists tasks from the selected `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, or `vael.json`, plus `package.json` `"scripts"` names it does not already define, and exits `0`. `vjs tasks <name>` (or the optional alias `vjs tasks run <name>` when no file or task named `run` exists) runs that task and its dependencies through `neotales-exec-script 0.1.2` (`for`/`while`/`continue` blocks, `$#`, `$0 = vrun`, unbound positionals as empty string, fail-fast on). Arguments after the task name are forwarded literally and appended to the final task command (`$1`, `$2`, … on that task only when `$#` is not referenced). A non-zero dependency stops the schedule.

Top-level shorthand (`vjs build`, `vjs test:all`) runs the task only when no regular file of that name exists. A reserved subcommand name runs only as `vjs tasks <name>`. `vjs tasks build` runs the task even if a file named `build` exists.

| `tasks` option    | Behavior                                                                                                                                           |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| `--config <path>` | Use this `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, or `vael.json`. `package.json` is not accepted here.                                                                         |
| `--no-config`     | Disable discovery. A following token is a file, not a task. `vjs tasks --no-config` exits `2` (`` `--no-config` disables vael.jsonc discovery ``). |
| `-h`, `--help`    | Print `tasks` help. Does not load a manifest.                                                                                                      |

`tasks` rejects `--allow-remote`, `--no-allow-remote`, `--no-node-compat`, `--node-globals`, `--no-node-globals`, `--no-npm`, `--no-npm-cjs`, `--no-peer`, `--frozen-lockfile`, and `--offline`. A task named in `vaeljs.jsonc` / `vaeljs.json` / `vael.jsonc` / `vael.json` always wins over a same-named `package.json` script. Scripts are read as strict JSON (comments and trailing commas are not scripts), a `package.json` over 1 MiB is rejected, and no lifecycle hook is ever executed. There is no task `env` field. Use a `KEY=VALUE` prefix. A missing manifest on list or run exits `2` (`no vael.jsonc found`). A missing task name exits `2` (`no task '<name>'`). Schema, `cwd` containment, and the dependency schedule are in [vaeljs.jsonc & Workspaces](/cli/vael-jsonc/).

### Run Tests (`test`)

```sh
vjs test [options] <file-or-glob>...
vjs-lite test [options] <file-or-glob>...
vjs test -j 1 --filter smoke "tests/**/*.test.ts"   # serial; only tests whose name contains "smoke"
```

- Requires at least one file path or case-sensitive shell-style glob; there is **no** default file discovery.
- Matching files are sorted and deduplicated, and **each file runs in a fresh runtime**.
- Options (`--config`, `--no-config`, `--no-node-compat`, `--allow-remote`, `--no-allow-remote`, `--no-npm`, `--no-npm-cjs`, `--frozen-lockfile`, `--offline`) may appear **before or after** `test` in both `vjs` and `vjs-lite`.
- `-j <N>`, `--jobs <N>`, and `--jobs=<N>` set how many test files run in parallel. The default is automatic (CPU count, capped); `--jobs 1` (or `-j 1`) runs serially in completion order per file. The value must be a positive integer (`>= 1`); zero, negative, or non-integer values exit `2`. The flag may be given only once. `VAELJS_TEST_JOBS=<N>` sets the same default when the flag is omitted (a malformed value is rejected at startup, exit `2`); an explicit `-j`/`--jobs` wins.
- `--filter <pattern>` and `--filter=<pattern>` run only tests whose name contains `<pattern>` as a substring (quoted globs and substrings both work, e.g. `--filter "clamp bounds"`); non-matching tests are reported as skipped. The flag may be given only once and requires a non-empty substring. Like `--jobs`, it goes after `test` (before `--`).
- Use `--` to end option parsing before a pattern starting with `-`.
- A file that registers zero tests, leaves a pending `test("name")`, leaves an unhandled rejection, or leaves unsettled work fails with exit code `1`.

### Emit Declarations (`types`)

```sh
vjs types [--profile <v8|lite>] [--out-dir <dir>]
vjs-lite types [--profile <lite|v8>] [--out-dir <dir>]
```

- `--profile <v8|lite>`: selects which runtime surface to emit (`vjs` defaults to `v8`; `vjs-lite` defaults to `lite`).
- `--out-dir <dir>`: writes the multi-file `types/` directory (`index.d.ts`, `globals.d.ts`, `vael/*.d.ts`, `node/*.d.ts`) instead of printing a single bundled `.d.ts` to stdout.
- `--help` / `-h` after `types` prints `types`-specific help.
- `types` rejects `--config`, `--no-config`, `--no-node-compat`, `--allow-remote`, `--no-allow-remote`, inline `KEY=VALUE`, and any non-default npm flag (`--no-npm`, `--no-npm-cjs`, `--no-peer`, `--frozen-lockfile`, `--offline`).

### Interactive REPL (`repl`)

```sh
vjs repl [options]
vjs-lite repl [options]
```

`repl` starts the first-party interactive shell on either binary. Running `vjs` or `vjs-lite` with no arguments on a terminal also starts it. Runtime options such as `--allow-remote`, `--config`, `--no-config`, `--no-node-compat`, `--node-globals`, and the npm flags (`--no-npm`, `--no-npm-cjs`, `--no-peer`, `--frozen-lockfile`, `--offline`) may precede or follow `repl`. It accepts no positional arguments, no `-e`/`--eval`, no `--` terminator, no `--local-cjs-root`, and no inline `KEY=VALUE` assignments; unknown options exit `2`. `repl --help` must be used alone.

### Language Server (`lsp`)

:::note[`vjs` Only (`v0.0.0-alpha.3`)]
`vjs lsp` (`vaeljs-lsp`) is included in `vjs` (`v0.0.0-alpha.3` and later).
:::

```sh
vjs lsp [options]
```

Starts the pure-Rust JSON-RPC 2.0 Language Server Protocol server over standard I/O without booting V8 or running guest JavaScript. Syntax parsing and AST extraction run in an isolated child worker (`vjs lsp --parse-worker`) so malformed or deeply nested edits cannot crash the long-lived LSP server.

| `lsp` Option           | Behavior                                                                                                            |
|------------------------|---------------------------------------------------------------------------------------------------------------------|
| `--stdio`              | Communicate over stdin/stdout (default transport).                                                                  |
| `--profile <v8\|lite>` | Select runtime profile (`v8` or `lite`, default `v8`) for embedded `vaeljs-dts` completions and module diagnostics. |
| `--project <dir>`      | Set an explicit project or workspace root directory (must exist; exits `2` otherwise).                              |
| `--config <path>`      | Use an explicit manifest (`vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, or `vael.json`) instead of upward discovery. |
| `--no-config`          | Disable manifest discovery (`vaeljs.jsonc` / `vaeljs.json` / `vael.jsonc` / `vael.json`).                          |
| `--no-node-compat`     | Disable built-in `node:*` compatibility module resolution in diagnostics/completions.                               |
| `-h`, `--help`         | Print `lsp`-specific help.                                                                                          |

`lsp` rejects `--allow-remote`, `--no-allow-remote`, and any non-default npm flag (`--no-npm`, `--no-npm-cjs`, `--no-peer`, `--frozen-lockfile`, `--offline`).

### Database Migrations (`db migrate`)

:::note[`vjs` Only (`v0.0.0-alpha.3`)]
`vjs db migrate` is included in `vjs` (`v0.0.0-alpha.3` and later) and is available in `vjs` only.
:::

```sh
vjs db migrate <subcommand> [options]
```

| `db migrate` Subcommand | Behavior & Specific Flags                                                                                                                                                                                                               |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `new <name>`            | Create the next sequential migration files (`0001_name.up.sql` and `.down.sql`). Options: `--dir <path>`, `--single-file` (`NNNN_name.sql` with `-- migrate:up` / `-- migrate:down`), `--no-down`, `--config`, `--no-config`, `--json`. |
| `status`                | Read-only inspection of applied, pending, drift, and dirty state without creating ledger tables. Supports `--json`.                                                                                                                     |
| `plan`                  | Validate checksums and preview planned steps without executing SQL writes. Options: `--direction <up\|down>` (default `up`), `--step <n>`, `--to <version>`, `--show-sql`, `--json`.                                                    |
| `verify`                | Verify local migration files and optionally validate consistency with the database ledger. Options: `--offline`, `--json`.                                                                                                              |
| `up`                    | Apply pending migrations. Options: `--step <n>`, `--to <version>`, `--dry-run`, `--json`.                                                                                                                                               |
| `down`                  | Roll back applied migrations (defaults to `--step 1`; never rolls back all implicitly). Options: `--step <n>`, `--to <version>` (`0` reverts all non-baseline migrations), `--dry-run`, `--json`.                                       |
| `reset`                 | Roll back all applied migrations down to baseline (no-op on empty/uninitialized databases). Requires `--yes`; supports `--dry-run`, `--json`.                                                                                           |
| `flatten`               | Compact applied legacy migrations into an irreversible baseline (SQLite and PostgreSQL only). Requires `--baseline <file>` and `--yes`; optional `--legacy-max <ver>`, `--json`.                                                        |
| `reconcile`             | Clear a dirty migration marker on MySQL or MariaDB after manual operator inspection. Requires `--outcome <applied\|reverted>` and `--yes`; supports `--json`.                                                                           |

#### Common `db migrate` Options

| Option                                                                 | Behavior                                                                                                                                                                                                     |
|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--config <path>` / `--no-config`                                      | Use an explicit manifest (`vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, or `vael.json`) or disable upward discovery.                                                                                            |
| `--url <dsn>` / `--url-env <VAR>`                                      | Database DSN (`sqlite:`, `postgres://`, `mysql://`, `mariadb://`, `mssql://`) or env var holding the DSN. Cannot combine `--url`/`--url-env` with `--driver`, `--host`, `--port`, `--database`, or `--user`. |
| `--driver <name>`                                                      | `sqlite \| postgres \| mysql \| mariadb \| mssql`.                                                                                                                                                           |
| `--host <host>`, `--port <port>`, `--database <name>`, `--user <user>` | Individual connection overrides (or SQLite file path / `":memory:"` via `--database`).                                                                                                                       |
| `--password-env <VAR>`, `--password-file <path>`                       | Read database password from an environment variable or regular non-symlink UTF-8 file (`<= 64 KiB`). Cannot be combined or repeated.                                                                         |
| `--tls` / `--no-tls`, `--tls-mode <mode>`, `--ca-file <path>`          | TLS mode (`verifyFull \| insecure \| plaintext`, defaults to `verifyFull`). `--ca-file` requires `verifyFull`.                                                                                               |
| `--dir <path>`                                                         | Migrations directory (default `./migrations`).                                                                                                                                                               |
| `--table <name>`, `--schema <name>`, `--module <name>`                 | Ledger table name (default `_vael_migrations`), schema (`public` / `dbo`), and logical module identity (default `app`).                                                                                      |
| `--baseline-version <n>`, `--lock-timeout-ms <ms>`                     | Flatten baseline version (`>= 1`) and lock wait timeout in ms (default `30000`).                                                                                                                             |
| `--managed-objects <csv>`, `--bind <key=ident>`                        | Comma-separated `table` or `schema.table` list checked on first registration; repeatable `{{key}}` identifier bindings.                                                                                      |
| `--json`                                                               | Emit structured JSON on stdout (and JSON errors on stderr).                                                                                                                                                  |

#### Secret Hygiene & Configuration Precedence

`vjs db migrate` enforces strict secret hygiene so credentials never leak into process `argv` or committed manifests:

- **`--password` is rejected:** Passing `--password` or `--password=...` on the command line exits with code `2` without echoing the secret. Use `--password-env <VAR>`, `--password-file <PATH>`, or `VAELJS_DB_PASSWORD`.
- **Inline URL passwords on argv are rejected:** Passing `--url postgres://user:pass@host/db` is rejected; use `--url-env <VAR>`, `VAELJS_DB_URL` / `DATABASE_URL`, or `--password-env` / `--password-file`.
- **No plaintext secrets in a manifest:** The `"db"` block accepts `"passwordEnv"` and rejects `"password"`, `"url"`, or inline `://user:pass@` strings (`SecretInManifest`).
- **Precedence:** `CLI flags` > `Environment variables` (`VAELJS_DB_URL` / `DATABASE_URL` / `VAELJS_DB_*`) > manifest `"db"` section.

## Options Reference

| Option                                | Runtimes | Behavior                                                                                                                                                             |
|---------------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--config <path>` / `--config=<path>` | Both     | Load an explicit `vaeljs.jsonc`, `vaeljs.json`, `vael.jsonc`, or `vael.json` instead of upward discovery. `add` and `install` also accept `package.json`. Cannot combine with `--no-config`.         |
| `--no-config`                         | Both     | Disable automatic upward `vaeljs.jsonc` / `vaeljs.json` / `vael.jsonc` / `vael.json` discovery.                                                                                                       |
| `--local-cjs-root <dir>`              | Both     | Opt-in confined `createRequire()` root for local ESM scripts (requires Node compatibility; not inherited by workers or `node:vm`; `v0.0.0-alpha.16`+).               |
| `--allow-native`                      | `vjs`    | Opt-in V8 Node-API loader (`vaeljs-napi`, requires `--features native-addons`) for trusted local `.node` files; `vjs-lite` rejects fail-closed (`v0.0.0-alpha.18`+). |
| `--no-node-compat`                    | Both     | Disable `node:*` modules, Node globals, npm CommonJS, and extra WinterCG globals while keeping native `TextEncoder`, `TextDecoder`, `URL`/`URLSearchParams`, and the WebCrypto subset. |
| `--node-globals`                      | Both     | Add `global`, `process`, `Buffer`, `setImmediate`, and `clearImmediate`. Default `off`; Web globals are already enabled. Cannot be combined with `--no-node-compat`. |
| `--no-node-globals`                   | Both     | Force the five Node-specific globals off, overriding `VAELJS_NODE_GLOBALS`; Web globals remain enabled. Cannot be combined with `--node-globals`.                    |
| `--only-explicit`                     | Both     | Use only CLI permission flags: ignore `VAELJS_*` permission env vars and manifest `permissions` (`VAELJS_POLICY` ignored; an explicit CLI `--policy` is kept). The console/entry-file baseline still applies underneath unless denied. See [Permissions](/guides/permissions/). |
| `--allow-all` / `--deny-all`          | Both     | Grant / veto every permission domain. Denies always win. `--allow-all` keeps `--allow-native`, `--allow-remote`, and `--allow-scripts` as separate gates. See [Permissions](/guides/permissions/). |
| `--allow-fs` / `--deny-fs`            | Both     | Filesystem rules: verbs `read,list,write,remove,metadata,link,watch`; selectors `path:`, `tree:`, `vpath:`, `vtree:`, `npm:`, `npm-tree:`. |
| `--allow-env` / `--deny-env`          | Both     | Environment rules: verbs `read,list,write,remove` (`read` includes `list`); selectors `key:`, `glob:`. |
| `--allow-net` / `--deny-net`          | Both     | Network rules: verbs `dns,connect,listen,accept,send,receive,ipc`; selectors `name:`, `host:`, `cidr:`, `ipc:`. |
| `--allow-run` / `--deny-run`          | Both     | Process/worker rules: verbs `spawn,shell,kill,worker`; selectors `bin:`, `pid:`, `entry:`. |
| `--allow-ffi` / `--deny-ffi`          | Both     | FFI rules: verbs `open,symbol,call,callback,memory`; selectors `lib:`, `image:self`, `image:raw`. |
| `--allow-native=<verbs>@addon:<file>` | Both     | Scoped native-addon rule: verb `load`, selector `addon:<path>.node`. Also flips the bare `--allow-native` host switch; `vjs-lite` cannot load addons. |
| `--deny-native`                       | Both     | Veto native addon loading (bare form = all native verbs/targets). |
| `--allow-sys` / `--deny-sys`          | Both     | System rules: verbs `read,write,control,stdin,stdout,stderr,vm,host`; selectors `resource:<name>`, `op:<specifier>#<export>`. |
| `--policy=<file>`                     | Both     | Trusted JS policy script run in an isolated policy VM (≤256 KiB; may be given once). See [Permissions](/guides/permissions/#--policyfile--vaeljs_policy-the-isolated-policy-vm). |
| `--use-bundled-ca`                    | Both     | Bundled Mozilla root store (the default). See [CA Certificates](/guides/ca-certificates/). |
| `--use-system-ca`                     | Both     | First usable OS CA bundle file (Linux/BSD). Fails at startup on macOS/Windows. See [CA Certificates](/guides/ca-certificates/). |
| `--use-openssl-ca`                    | Both     | Pure-Rust OpenSSL locations: honors `SSL_CERT_FILE` / `SSL_CERT_DIR` without linking OpenSSL. See [CA Certificates](/guides/ca-certificates/). |
| `--allow-remote`                      | Both     | Enable `https:`, `gh:`, `github:`, `jsr:`, and network `npm:` fetches.                                                                                               |
| `--no-allow-remote`                   | Both     | Force remote loading off, overriding `VAELJS_ALLOW_REMOTE`.                                                                                                          |
| `--frozen-lockfile`                   | Both     | Refuse any `npm:` or `package.json` resolution not pinned in `vael.lock`.                                                                                            |
| `--offline`                           | Both     | Refuse network fetches for npm packages; resolve strictly from the verified CAS cache.                                                                               |
| `--no-npm`                            | Both     | Disable `npm:` specifiers and `package.json` dependency/`#imports` resolution.                                                                                       |
| `--no-npm-cjs`                        | Both     | Keep `npm:` ESM loading and reject CommonJS package files. Does not unlock user-script `.cjs`. User entrypoints stay strict ESM either way.                          |
| `--no-peer`                           | Both     | Do not auto-install missing required npm `peerDependencies` (`v0.0.0-alpha.24`+). Auto-install is the default for `add`, `install`, and runtime `npm:` resolution; `types`, `lsp`, `db`, and `tasks` reject the flag. |
| `-j <N>`, `--jobs <N>`, `--jobs=<N>`    | Both     | `test` only: parallel test-file jobs (positive integer, given once). Default: automatic (CPU count, capped). `--jobs 1` runs serially. `VAELJS_TEST_JOBS` sets the default. See [Run Tests](#run-tests-test). |
| `--filter <pattern>`, `--filter=<pattern>` | Both  | `test` only: run only tests whose name contains `<pattern>` as a substring (given once, non-empty). See [Run Tests](#run-tests-test).                                       |
| `--env-file <path>`, `--env-file=<path>` | Both     | Startup-only, repeatable: load dotenv variables (later file wins; precedence inline `KEY=VALUE` > process env > env files). Missing file exits `2`; a trailing `?` (e.g. `./.env.secret?`) makes it optional. Rejected by `types` and `tasks`. See [Env files](#env-files---env-file----env-file-if-exists). |
| `--env-file-if-exists <path>`, `--env-file-if-exists=<path>` | Both | Startup-only, repeatable: like `--env-file`, but a missing file is skipped (a trailing `?` stays part of the literal filename). See [Env files](#env-files---env-file----env-file-if-exists). |
| `-e`, `--eval <code>`                 | Both     | Evaluate code instead of a file. See [Inline code](#inline-code--e----eval).                                                                                         |
| `-h`, `--help`                        | Both     | Print concise help (alone, after `test`, `types`, `tasks`, `add`, `install`, `remove`, `outdated`, `audit`, `dedupe`, `prune`, `link`, `unlink`, after `lsp` in `vjs`, or after `--allow-remote`). The text links here. |
| `-V`, `--version`                     | Both     | Print `<name> <version>` (e.g., `vjs 0.0.0-alpha.28`).                                                                                                               |
| `--`                                  | Both     | End option parsing so a file or glob starting with `-` can be passed.                                                                                                |

## Permissions

Runtime runs are **deny-by-default**: with no permission flags, `VAELJS_*` permission variables, or manifest `permissions`, only console output (`sys:stdout,stderr@resource:stdio`) and reading the entry file itself are granted. Full reference — every domain, verb, and selector, precedence, manifest blocks, policy scripts, the `Vael.permissions` runtime API, and recipes — is in [Permissions](/guides/permissions/).

Flag grammar (repeatable; invalid flags exit `2` at startup):

```sh
--allow-<domain>                                  # all verbs, all targets
--allow-<domain>=<verb>[,<verb>|*]                # chosen verbs, all targets
--allow-<domain>=<verb>[,<verb>]@<kind>:<payload> # chosen verbs, one selector
--deny-<domain>[=<verb>[,<verb>]@<kind>:<payload>] # veto; denies always win
--allow-all | --deny-all                         # every domain at once
--only-explicit                                  # ignore VAELJS_* env + manifest permissions
--policy=<file>                                  # isolated policy VM script (see VAELJS_POLICY)
```

Examples: `--allow-env=read@glob:APP_*`, `--deny-fs=write@path:./secret`, `--deny-sys=stdout,stderr`, `--allow-net=connect@host:api.example.com:443`, `--allow-run=spawn@bin:/usr/bin/git`.

## CA Certificates (CA Root Stores)

One process-wide TLS root store is resolved at startup for `fetch()`, `vael:fetch`, `node:https`/`node:tls`/`node:http2`, `vael:s3`, remote/package HTTPS, and the other TLS consumers. The **last** `--use-*-ca` flag wins; extra anchors from `VAEL_EXTRA_CA_CERTS` / `NODE_EXTRA_CA_CERTS` / `SSL_CERT_FILE` are appended on top. Full precedence, formats, limits, and platform recipes are in [CA Certificates](/guides/ca-certificates/).

| Flag | Base store |
| --- | --- |
| `--use-bundled-ca` (default) | Bundled Mozilla roots (`webpki-roots`), every platform. |
| `--use-system-ca` | First usable OS CA bundle file (Linux/BSD paths; never unioned). Startup error on macOS/Windows. |
| `--use-openssl-ca` | Pure-Rust OpenSSL locations: `$SSL_CERT_FILE` else standard bundle paths, plus `$SSL_CERT_DIR` else standard cert directories. No OpenSSL library is linked. |

```sh
VAEL_EXTRA_CA_CERTS=/etc/pki/tls/certs/corp-ca.pem vjs internal-api.vts
vjs --use-system-ca internal-api.vts        # Linux/BSD
SSL_CERT_FILE=/etc/ssl/cert.pem vjs --use-openssl-ca internal-api.vts
```

## Environment Variables

Both `vjs` and `vjs-lite` check `VAELJS_ALLOW_REMOTE` and `VAELJS_NODE_GLOBALS`, `vjs db migrate` checks `VAELJS_DB_*` / `DATABASE_URL`, and runtime runs check the permission and CA variables below:

| Variable                                                                                                                              | Accepted Values                                        | Behavior                                                                                                                                                                                                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `VAELJS_ALLOW_REMOTE`                                                                                                                 | `1`, `0`, `true`, `false` (case-insensitive)           | Enables or disables remote loading when neither `--allow-remote` nor `--no-allow-remote` is passed. Any invalid value is rejected at startup (exit code `2`), even when an explicit flag overrides it.                                     |
| `VAELJS_NODE_GLOBALS`                                                                                                                 | `1`, `0`, `true`, `false` (case-insensitive)           | Enables or disables the opt-in Node globals when neither `--node-globals` nor `--no-node-globals` is passed. An explicit flag wins; `--no-node-compat` wins over the environment. An invalid value is rejected at startup (exit code `2`). |
| `VAELJS_DB_URL`, `DATABASE_URL`                                                                                                       | Non-empty DSN string                                   | Connection URL for `vjs db migrate` (`VAELJS_DB_URL` takes precedence over `DATABASE_URL`).                                                                                                                                                |
| `VAELJS_DB_DRIVER`, `VAELJS_DB_HOST`, `VAELJS_DB_PORT`, `VAELJS_DB_NAME`, `VAELJS_DB_USER`, `VAELJS_DB_PASSWORD`                      | Driver / connection overrides                          | Override manifest `"db"` connection fields for `vjs db migrate` (`VAELJS_DB_PASSWORD` supplies the password without argv exposure).                                                                                                    |
| `VAELJS_DB_TLS`, `VAELJS_DB_TLS_MODE`, `VAELJS_DB_CA_FILE`                                                                            | Boolean / `verifyFull \| insecure \| plaintext` / path | Override TLS settings for `vjs db migrate`.                                                                                                                                                                                                |
| `VAELJS_DB_DIR`, `VAELJS_DB_TABLE`, `VAELJS_DB_SCHEMA`, `VAELJS_DB_MODULE`, `VAELJS_DB_LOCK_TIMEOUT_MS`, `VAELJS_DB_BASELINE_VERSION` | Path / identifiers / integers                          | Override migration directory and ledger options for `vjs db migrate`.                                                                                                                                                                      |
| `VAELJS_TEST_JOBS`                                                                                                      | Positive integer (`>= 1`)                              | Default parallel test-file jobs for `test` when neither `-j` nor `--jobs` is passed. A malformed value is rejected at startup (exit code `2`). See [Run Tests](#run-tests-test).                                                                |
| `VAELJS_ALLOW_ALL`, `VAELJS_DENY_ALL`                                                                                                 | `1`/`true` on; `0`/`false`/empty ignored                 | Mirror `--allow-all` / `--deny-all`; other values are a startup error. See [Permissions](/guides/permissions/).                                                                                                                               |
| `VAELJS_ALLOW_<DOMAIN>`, `VAELJS_DENY_<DOMAIN>` (`FS ENV NET RUN FFI NATIVE SYS`)                                                    | `1`/`true` = bare domain rule; else `;`/newline-separated rule bodies (e.g. `read@key:FOO`) | Mirror `--allow-<domain>` / `--deny-<domain>`. Empty/`0`/`false` ignored.                                                                                                                                                                      |
| `VAELJS_PERMISSIONS`                                                                                                                   | Whitespace-separated complete `--allow-*`/`--deny-*` flags | Combined permission layer, unioned with CLI flags (denies still win).                                                                                                                                                                          |
| `VAELJS_POLICY`                                                                                                                        | Non-empty local policy-script path                       | Mirror of `--policy=<file>`; an explicit CLI `--policy` overrides it entirely, and `--only-explicit` ignores it.                                                                                                                               |
| `VAELJS_EXTRA_CA_CERTS`, `NODE_EXTRA_CA_CERTS`                                                                                         | Path to a PEM bundle (single raw DER also accepted)      | Extra trust anchors appended to the active base store (in that order, then `SSL_CERT_FILE` when not the OpenSSL primary). Strict: missing/oversized/cert-free fails startup; symlinks rejected. See [CA Certificates](/guides/ca-certificates/). |
| `SSL_CERT_FILE`                                                                                                                        | Path to a PEM bundle                                     | Primary bundle in `--use-openssl-ca` mode (strict); appended extra in bundled/system modes. Regular-file symlinks followed.                                                                                                                      |
| `SSL_CERT_DIR`                                                                                                                         | Path to a certificate directory                          | Only in `--use-openssl-ca` mode: that directory only; unreadable explicit directory is a startup error.                                                                                                                                          |

## Exit Codes

Both `vjs` and `vjs-lite` use the same exit code contract:

| Code | Meaning                                                                                                                                                                                                                                                                                                     |
|------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `0`  | The entry module finished cleanly, every selected test file passed, or `db migrate` succeeded.                                                                                                                                                                                                              |
| `1`  | Runtime failure: module compile/load/strip error, uncaught exception, unhandled rejection, non-converging job queue, failing/pending test, a test file registering zero tests, or a migration/ledger/drift/database error in `vjs db migrate`.                                                              |
| `2`  | Startup failure: invalid CLI flags or `VAELJS_ALLOW_REMOTE`, missing/invalid explicit `--config`, missing `--project` directory on `lsp`, unreadable or unsupported entry file, a test glob that failed to expand, or invalid `db migrate` usage / secret-hygiene rejection / missing `--yes` confirmation. |

If the entry module exits via `node:process` (`process.exit(code)` or `process.exitCode`), the process exits with `code & 0xff`.

## `argv[0]` Symlink Behavior

Both binaries inspect `argv[0]` at startup, extract the basename, and strip a trailing `.exe` suffix on Windows. If you symlink `vjs` as `vael`, usage lines and error prefixes automatically use `vael:` instead of `vjs:`.

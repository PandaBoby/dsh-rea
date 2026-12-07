<div align="center">

<img src="./docs/assets/banner-2026.jpg" width="1000" alt="dsh-rea — 274 reverse-engineering tools behind one switch" />

# dsh-rea

**274 reverse-engineering tools behind one switch.**

A [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) plugin bundle that mounts the
REA (Reverse Engineer Anything) MCP server as the `rea` tool namespace. Turn it on while you are
investigating an app, and off the moment you are done.

[![npm](https://img.shields.io/npm/v/@panda-boby%2Fdsh-rea?color=cb3837&label=npm&style=flat-square)](https://www.npmjs.com/package/@panda-boby/dsh-rea)
[![license: MIT](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](./LICENSE)
[![node](https://img.shields.io/badge/node-%5E22.23.4%20%7C%7C%20%5E24.22.1%20%7C%7C%20%3E%3D26.12.1-339933?style=flat-square)](https://nodejs.org)
[![validate](https://github.com/PandaBoby/dsh-rea/actions/workflows/validate.yml/badge.svg?style=flat-square)](https://github.com/PandaBoby/dsh-rea/actions/workflows/validate.yml)
[![engine](https://img.shields.io/badge/engine-rea--agents%40latest-5c4ee5?style=flat-square)](https://www.npmjs.com/package/rea-agents)

<sub>**English** · [简体中文](./README.zh.md)</sub>

<code>dsh plugin --profile desktop add @panda-boby/dsh-rea</code>

<br />

<img src="./docs/assets/how-it-connects-2026.jpg" width="1000" alt="The Plugins-page switch, the rea-mcp bridge row and the rea tool namespace" />

<sub>The Plugins page carries the dsh-rea card, the card composes the rea-mcp bridge row, and the row is what brings the rea namespace into a session.</sub>

</div>

## What it does

Turn the switch on and the session gains `mcp__rea__*` tools for inspecting native binaries,
firmware, Electron and JavaScript apps, websites and managed runtimes. Ask about a feature you want
to understand, and the agent can look inside the shipped artifact, explain how it works, and show
the evidence behind each conclusion.

Turn the switch off and the namespace disappears, along with the tool schemas it costs you on every
request.

## What it is not

- **Not the engine.** No analysis code, no model code, no tool implementations. Every tool comes
  from the [`rea-agents`](https://www.npmjs.com/package/rea-agents) npm package at run time.
- **Not a fork.** The connection is one `@deepseek-ai/dsh-mcp-client` row pointed at
  `npx -y rea-agents@latest mcp`. What this package adds is packaging: a bundle, so the Plugins page
  can show it as a switch you can click.

> [!IMPORTANT]
> While the switch is on, all 274 REA tool schemas travel in **every** request — roughly 94K tokens
> of context at `rea-agents@7.0.0`. That is the whole point of the switch: turn it off when the
> investigation ends.

## Get started

### 1. Install

From the npm registry:

```sh
dsh plugin --profile desktop add @panda-boby/dsh-rea
```

Or straight from GitHub:

```sh
dsh plugin --profile desktop add github:PandaBoby/dsh-rea
```

`--profile` names the profile to change (`desktop`, `web`, …). The install also selects the bundle,
so the `rea` tools appear right away. Working on this package itself? Install from your checkout
instead:

```sh
dsh plugin --profile desktop add /absolute/path/to/dsh-rea
```

> [!NOTE]
> The **unscoped** `dsh-rea` on npm belongs to another publisher (`dushudou/dsh-rea`). This
> repository publishes as `@panda-boby/dsh-rea` only.

### 2. Make sure the engine can start

```sh
npx -y rea-agents@latest --version   # prints 7.0.0 or newer on a supported runtime
```

The engine is not downloaded at install time: the bridge runs `npx -y rea-agents@latest mcp`, so the
first tool sync after the switch is on fetches the newest release and caches it. If this command
fails, see [Requirements](#requirements).

You do not have to track REA releases yourself, either: the bridge asks for `@latest`, so every
switch-on after a REA release picks the new engine up. See
[Staying on the newest engine](#staying-on-the-newest-engine).

### 3. Ask for something

**Plugins page → Installed plugins → dsh-rea → On**, then prompt as usual:

```text
Work out how the search feature in <app> works, show the evidence, then implement something similar in my project.
```

Tools register as `mcp__rea__*`. When the investigation is over, turn the switch back off.

## Cost

The `rea` namespace is expensive because its schemas are sent with every request:

| State | Tools sent | Tool-definition context |
| --- | --- | --- |
| dsh-rea off | built-in tools only | ~2K–8K tokens |
| dsh-rea on | built-in + 274 | **~94K tokens** |

Measured from the engine's `tools/list` response, priced the way the harness prices it
(`ceil(characters / 4)`): 274 tools at `rea-agents@7.0.0` serialize to ~378K characters, about 94K
tokens. The figure moves with the REA release — 6.10.1 priced at ~80K, 6.9.0 at ~82K, and 6.5.0 at
~199K for its 207 tools.

Do not price the raw `tools/list` response by size. The harness forwards only `name`, `description`
and `parameters`; a release that also advertises `outputSchema` per tool inflates the raw response
without costing the model anything. At 6.9.0 that response was 4.44 MB, of which 4.09 MB was
`outputSchema`, against 0.31 MB of characters actually sent. Since 6.10 the server omits
`outputSchema` by default on its own — it only appears with
`REA_MCP_OUTPUT_SCHEMA_PROFILE=compact`, which the bridge does not set. An earlier version of this
README priced the raw response and reported ~200K tokens for 6.9.0; that number belongs to 6.5.0.

To measure it yourself, the context gauge above the composer splits usage into system prompt, tool
definitions and messages: compare the tool-definition line with the switch on and off. Or read the
newest `request/header` in `~/.dsh/sessions/` and count the `mcp__rea__*` entries.

## Staying on the newest engine

This package pins nothing. [`cordis.patch.yml`](./cordis.patch.yml) launches `npx -y
rea-agents@latest mcp`, so the engine is whatever npm serves as `latest` at the moment the bridge
starts — not at install time, and not when this package was published.

That means an update reaches you on the **next switch-on that re-syncs the tools**: turn dsh-rea off
and on again, or restart the harness with the switch already on. A child process that is already
running keeps the engine it started with until the row is disposed, so toggling the switch is what
actually moves an open session onto a newer release. With HMR on (the Desktop and Web default) no
restart is needed.

The npx cache is keyed per spec, so `@latest` re-queries the registry each time and a new release
needs no cache clearing. Rather than trust the version printed in this README, ask npm what `latest`
resolves to now:

```sh
npx -y rea-agents@latest --version
```

Pin a version in `args` when you need the tool list to stop moving; see
[Configuration](#configuration).

## Upgrading across REA 7.0

`rea-agents` 7.0.0 is a breaking release on the engine's own disk format. Sessions you start fresh
are unaffected — nothing to do. What breaks is **REA data written by 6.x**:

- Evidence records now require `evidence_format: 2`. Observations, bundles and snapshots saved by
  6.x are rejected; recreate them with 6.10 if you still need them.
- `subject.digest`, `subject.format` and `subject.architecture` collapsed into a single
  `subject.identity` (file identities use `sha256`). Snapshots use `target: {kind, identity}`.
- Artifact summaries from the 6.7 era must be recreated before `compare_artifacts` accepts them.

Because the bundle tracks `@latest`, this upgrade can land without you changing anything — that is
the trade the switch makes. If you keep analysis data between sessions, pin `rea-agents@6.10.1` in
`args` until you have migrated, then unpin. For one-off investigations that end with the switch
turning off, there is nothing to migrate.

## Why a bundle

Dropping the same six lines into `~/.dsh/cordis.patch.yml` works, but that row is invisible to the
Plugins page — the page lists **bundles** (packages that carry a `dsh.bundle.patch`), not
free-standing rows. Wrapping the row in a bundle is what turns it into a switch you can click, and
click back off after the investigation.

## Requirements

- DeepSeek Harness with a Plugins page (Desktop and Web profiles both have one).
- **Node `^22.23.4 || ^24.22.1 || >=26.12.1`.** `rea-agents` 6.8.0 and later refuse to start on
  anything older: the server prints the requirement and exits, so the bridge ends up with zero tools
  instead of an error.
- Network access the first time the switch is turned on, so `npx` can fetch the newest release.
  Later starts reuse the npm cache.

## Configuration

Defaults live in [`cordis.patch.yml`](./cordis.patch.yml). Override the `rea-mcp` row from your
profile patch when you need to pin a REA version, raise the call timeout for slow decompilation, or
make startup failures loud:

```yaml
- id: rea-mcp
  config:
    serverName: rea
    transport: stdio
    command: npx
    args: ["-y", "rea-agents@7.0.0", "mcp"]
    toolCallTimeoutMs: 600000
    failOnStartupError: false
```

A patch **replaces** a row's whole `config` rather than merging into it, so restate every key you
want to keep.

| Key | Default | Meaning |
| --- | --- | --- |
| `serverName` | `rea` | Namespace of the tool names (`mcp__rea__<tool>`); max 32 chars |
| `command` / `args` | `npx` + `-y rea-agents@latest mcp` | The stdio server to launch |
| `toolCallTimeoutMs` | `60000` | Per-call budget; raise it for long analyses |
| `failOnStartupError` | `false` | When `true`, a failed start raises instead of silently yielding no tools |
| `reconnect` | built-in policy | Retry and backoff when the child process drops |

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| No `rea` namespace at all | Bundle not selected in the profile | Turn the switch on; if you added it as a plain dependency, add it to `dsh.profile.bundles` too |
| Namespace exists, zero tools | The engine refused to start — usually an unsupported Node, or `npx` could not reach the registry on first sync | Run `npx -y rea-agents@latest --version` in the same environment; set `failOnStartupError: true` to surface the next failure |
| Tools appear, calls time out | Default 60 s per-call budget | Raise `toolCallTimeoutMs` |
| You need a fixed engine | `@latest` drifts with every release | Pin `rea-agents@x.y.z` in `args` |
| The tool count or cost does not match this README | You are on a different engine release — `@latest` moves | Run `npx -y rea-agents@latest --version`, then toggle the switch to reload the row |
| REA rejects data you saved earlier with `evidence_format` | The engine moved to 7.0, which reads only `evidence_format: 2` | Recreate the records with 6.10, or pin `rea-agents@6.10.1`; see [Upgrading across REA 7.0](#upgrading-across-rea-70) |

If you added `dsh-rea` to a profile as a plain dependency rather than through `dsh plugin add`, the
bundle is never composed: the profile's `dsh.profile.bundles` list is what selects it.

## FAQ

<details>
<summary><strong>Do I have to install REA separately?</strong></summary>

No. The bundle only declares the connection; `npx` fetches the newest `rea-agents` release on the
first sync after the switch is on. REA's own procedure guidance for the model is a separate skill,
deliberately not duplicated here.

</details>

<details>
<summary><strong>Does it upload the app I am analysing?</strong></summary>

This package contains no code — it declares one MCP row. Analysis runs locally through REA; what
reaches a model is the tool results, under your own provider's data policy.

</details>

<details>
<summary><strong>What happens to a running call when I turn the switch off?</strong></summary>

The row is withdrawn, the child process is disposed and the call is cancelled. Later requests are
~94K tokens lighter. With HMR on (the Desktop and Web default) no restart is needed; without HMR
the change applies on the next start.

</details>

<details>
<summary><strong>Why did the tool count change from 207 to 274?</strong></summary>

The schema count follows the engine, not this package. `rea-agents@7.0.0` serves 274 tools, up from
263 at 6.10.1, 255 at 6.9.0 and 207 at 6.5.0; the [bundle patch](./cordis.patch.yml) tracks
`@latest`, so the number moves when REA ships — and so does the tool-definition cost. Pin a version
if you need it stable, or read [Staying on the newest engine](#staying-on-the-newest-engine) to
follow releases on purpose. A major bump can also change REA's own data format; see
[Upgrading across REA 7.0](#upgrading-across-rea-70).

</details>

<details>
<summary><strong>How do I uninstall it?</strong></summary>

Plugins page → dsh-rea → **Remove**. Removal withdraws the row and allows deleting the package.
`npx` caches live outside the profile and stay until npm or `npx` cleans them up.

</details>

## Development

```sh
npm ci
npm run validate
```

`npm run validate` checks everything that can rot without anyone noticing: required manifest fields
and the paths they point at; that `cordis.patch.yml` parses as one `insert` of the `rea-mcp` row
using an `npx … mcp` command; that the `en` and `zh` locale cards expose the same keys; that the icon
is a real SVG; and that the newest [`CHANGELOG.md`](./CHANGELOG.md) entry matches `package.json`.
CI runs the same check on Node 22 and 24.

There is no source code to test here: the engine lives in `rea-agents`, and this repository only
declares how to reach it.

## Further reading

- [REA repository](https://github.com/morluto/rea) — what the tools do and how to drive them.
- [`rea-agents` on npm](https://www.npmjs.com/package/rea-agents) — releases and version history.
- [`CHANGELOG.md`](./CHANGELOG.md) — what changed in this bundle, and when.

## Contributing

Issues and pull requests are welcome: [PandaBoby/dsh-rea](https://github.com/PandaBoby/dsh-rea/issues).
Run `npm ci && npm run validate` before opening a pull request; CI runs the same command on Node 22
and 24. Bug reports about analysis behaviour belong to the
[REA repository](https://github.com/morluto/rea) instead.

## License

MIT — see [LICENSE](./LICENSE). REA itself is a separate project under its own license; this package
only declares how to connect to it.

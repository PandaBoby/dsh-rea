# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.4] - 2026-12-07

### Changed

- Redesigned the mark and both README figures. The old icon — a chip outline around a magnifier —
  described neither reverse engineering nor this package: the magnifier says "search", and the chip
  is generic hardware. The new mark is the product promise itself, a toggle, and it holds up at
  16 px because it is two shapes and a knob rather than a woven outline.
- The banner and the connection figure are now drawn by an image model
  (`gpt-image-2.6-sunburst`) instead of hand-authored SVG. Hand-drawing the artwork set a ceiling on
  how good these could look; the generated plates type every label correctly, including the
  monospace rows, and carry lighting and depth that the SVG could not.
- Both plates ship as JPEG rather than PNG. Palette quantization was tried first and rejected: on
  these dark gradients it produced visible banding around the toggle's glow, so the 256-colour files
  were thrown away rather than shipped. JPEG at q88/q90 keeps the gradient clean at a fraction of
  the size — the package went from 1.4 MB back down to 178 kB.
- The figures use new filenames (`banner-2026`, `how-it-connects-2026`). GitHub serves README images
  through a cache keyed by URL, so replacing the bytes behind `banner.png` left the old artwork on
  the repository page for an hour; a new path is what actually invalidates it.

### Note

- The mark is kept twice: `docs/assets/brand/app-icon.png` for raster contexts, and `icon.svg`
  redrawn by hand at the same proportions so the plugin card keeps a vector icon and `npm run
  validate` keeps a real SVG to check.

## [0.2.3] - 2026-12-07

### Changed

- Both READMEs were restructured to follow the layout of the upstream
  [REA README](https://github.com/morluto/rea): logo and headline first, one-sentence positioning,
  a `flat-square` badge row, the language switch as a `<sub>` line, and a hero figure with a `<sub>`
  caption — all inside one centered block. The long table-of-contents line is gone; the hero art is
  now the navigation. New `What it does` / `What it is not` sections state the scope before the
  install steps, matching upstream's `What REA does` before `Get started`.
- The banner is now an AI-generated plate (`docs/assets/banner-bg.png`, drawn with
  `gpt-image-2.6-sunburst`) with the type and chips layered on as vector in `banner.svg`. The
  background stays editable and the numbers on it remain exact, which matters because the tool count
  and token cost move with every REA release.

### Fixed

- `package.json` `files` listed `docs/assets/*`, which swept the 820 kB background plate into the
  published tarball even though only the rendered PNGs are needed. The two shipped images are now
  listed explicitly, taking the package from 1.4 MB to 621 kB.

## [0.2.2] - 2026-11-30

### Changed

- Documentation and both locale cards measure `rea-agents@7.0.0`: 274 tools, ~378K characters of
  harness-visible schema, ~94K tokens — up from 263 tools and ~80K tokens at 6.10.1. The banner and
  the how-it-connects figure were re-rendered with the new numbers.
- The pinned-version example in the `cordis.patch.yml` comment, in both READMEs and in the
  troubleshooting table moved from 6.10.1 to 7.0.0.
- The cost section now states that the engine stopped advertising `outputSchema` by default in
  6.10, so the ~4 MB gap between the raw `tools/list` response and what the model sees cannot
  reappear unless someone sets `REA_MCP_OUTPUT_SCHEMA_PROFILE=compact`.

### Added

- An "Upgrading across REA 7.0" section: 7.0.0 reads only `evidence_format: 2` and rejects Evidence
  saved by 6.x, collapses `subject.digest`/`format`/`architecture` into `subject.identity`, and
  requires 6.7-era artifact summaries to be recreated before `compare_artifacts`. Fresh sessions
  need no action; anyone keeping analysis data between sessions should pin `rea-agents@6.10.1`
  until they migrate.
- A troubleshooting row for the `evidence_format` rejection, and a pointer from the tool-count FAQ
  to that section.
- Both locale cards now say that a release can move REA's own on-disk data format, not just the
  engine and the tool list.

### Note

- No connection config changed: `rea mcp` and `rea --mcp` both still initialize under the harness's
  `npx -y rea-agents@latest mcp` row, and the Node requirement is unchanged at
  `^22.23.4 || ^24.22.1 || >=26.12.1`.

## [0.2.1] - 2026-11-29

### Fixed

- The tool-definition cost was overstated by roughly 2.5×. Both READMEs priced the raw `tools/list`
  response, but at 6.9.0 that response is 4.44 MB of JSON of which 4.09 MB is per-tool
  `outputSchema` — a field the harness never forwards to the model. Only `name`, `description` and
  `parameters` travel, and the harness prices those at `ceil(characters / 4)`, which puts 6.9.0 at
  ~82K tokens rather than the ~200K+ the docs claimed. The ~200K figure was measured at 6.5.0 and
  had been carried forward onto 6.9.0.
- The READMEs' history of tool counts (`207`, `255`) and raw response sizes (`2.94 MB`, `4.44 MB`)
  mixed two different things — tool counts that follow the engine, and JSON sizes that include
  `outputSchema`. The cost section now states which fields it measures.

### Changed

- Documentation and both locale cards measure `rea-agents@6.10.1`: 263 tools, ~319K characters of
  harness-visible schema, ~80K tokens. The banner and the how-it-connects figure were re-rendered
  with the new numbers.
- The engine badge reads `rea-agents@latest` instead of a pinned release, because that is what the
  bundle actually requests.
- The pinned-version example in the `cordis.patch.yml` comment, in both READMEs and in the
  troubleshooting table moved from 6.9.0 to 6.10.1.
- A new "Staying on the newest engine" section explains that the bundle requests `@latest`, that the
  engine is resolved when the bridge row starts (not at install time), that a running child keeps
  the version it started with until the row is disposed, and that toggling the switch is therefore
  what moves an open session onto a newer release.

## [0.2.0] - 2026-11-19

### Added

- Published to npm as `@panda-boby/dsh-rea` with `publishConfig.access = public`; the package
  name moved from the unscoped `dsh-rea`, which belongs to an unrelated publisher
  (`dushudou/dsh-rea`), to the `@panda-boby` scope.
- A 1280×640 banner (`docs/assets/banner.png`, SVG source beside it) used as the README hero and
  as the repository social preview, plus `docs/assets/how-it-connects.png`, a figure showing how
  the Plugins-page switch reaches the `rea` namespace through the `rea-mcp` row.
- `npm run validate` now also resolves every `<img src>` in the READMEs, and the assets ship in
  the tarball via a `docs/assets/*` entry in `files`.
- `npm run validate` now resolves every in-page anchor against the heading slugs, so a
  table-of-contents link cannot rot unnoticed.

### Changed

- Both READMEs restructured after the upstream REA documentation design: a centered hero
  with badges, in-page navigation and the single install command; an `[!IMPORTANT]` cost
  warning above the fold; a quick start of three named steps; troubleshooting followed by
  a collapsible FAQ; and a fixed closing order (further reading → contributing → license).
- Install commands in both READMEs now carry the `--profile <name>` flag `dsh plugin` requires,
  and lead with the registry install; the GitHub and local-checkout forms stay documented.
- A `[!NOTE]` callout states that the unscoped `dsh-rea` on npm is not this repository.

## [0.1.1] - 2026-11-18

### Added

- `npm run validate` (`scripts/validate.mjs`): checks the required manifest fields
  and every path they point at, that `cordis.patch.yml` is one `insert` of the
  `rea-mcp` row using an `npx … mcp` command, that the `en` and `zh` locale cards
  expose the same keys, that the icon is an SVG, and that the newest changelog
  entry matches the manifest version.
- A GitHub Actions workflow running that check on Node 22 and 24.
- A `Requirements` and a `Troubleshooting` section, and a note on adding the bundle
  to `dsh.profile.bundles` when it was installed as a plain dependency.

### Changed

- `engines.node` is now `^22.23.4 || ^24.22.1 || >=26.12.1`, the range
  `rea-agents` 6.8.0 and later accept. Older runtimes make the engine exit without
  serving tools, so the old `>=20` advertised a runtime that could not work.
- Documentation and both locale cards measure `rea-agents@6.9.0`: 255 tools, 4.44 MB
  of raw `tools/list` JSON, up from 207 tools and 2.94 MB at 6.5.0.
- The pinned-version example in the `cordis.patch.yml` comment moved from 6.5.0
  to 6.9.0.

### Fixed

- The English and Chinese READMEs had drifted apart — different sections, different
  numbers — and now carry the same structure, measurements and troubleshooting table.

## [0.1.0] - 2026-10-19

### Added

- Initial bundle: one `@deepseek-ai/dsh-mcp-client` row connected to
  `npx -y rea-agents@latest mcp`, addressed as `rea-mcp` so the Plugins page can
  switch the whole `rea` tool namespace on and off.
- Locale cards for `en` and `zh`, and a custom icon.

[0.2.4]: https://github.com/PandaBoby/dsh-rea/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/PandaBoby/dsh-rea/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/PandaBoby/dsh-rea/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/PandaBoby/dsh-rea/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/PandaBoby/dsh-rea/releases/tag/v0.2.0
[0.1.1]: https://github.com/PandaBoby/dsh-rea/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/PandaBoby/dsh-rea/releases/tag/v0.1.0

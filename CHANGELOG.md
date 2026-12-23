# Changelog

All notable changes to this project will be documented in this file. Each pull request adds a fragment in `.changelog/`; the Publish workflow folds them in here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.4.6 - 2026-12-23

### Changed

- Require the stable `@studiometa/js-toolkit` 4.0.0 (`^4.0.0`, previously `^4.0.0-alpha.1`) for the playground's own interface. Scripts in the preview are not affected: they use the version that the project declares in `dependencies` or `importMap`, v3 included ([#101])

### Fixed

- Emit the subpath entries of self-hosted dependencies as `<subpath>.entry.js` / `<subpath>.entry.d.ts`, so ad blocker filter lists no longer block a file because of its name (e.g. `TrackEvent.js` and EasyPrivacy's `/trackEvent.js` rule), which broke every script importing the barrel. The import map and `_headers` follow; only hard-coded `/static/deps/<specifier>/<subpath>.js` URLs need an update ([#100])

[#100]: https://github.com/studiometa/playground/pull/100
[#101]: https://github.com/studiometa/playground/pull/101

## 0.4.5 - 2026-11-23

### Dependencies

- Update dependency esbuild to v0.28.2 ([#97])

[#97]: https://github.com/studiometa/playground/pull/97

## 0.4.4 - 2026-11-16

### Dependencies

- Update dependency @studiometa/webpack-config-preset-tailwindcss-4 to v6.4.0 ([#90])

[#90]: https://github.com/studiometa/playground/pull/90

## 0.4.3 - 2026-11-16

### Dependencies

- Update dependency esbuild to v0.28.1 [SECURITY] ([#86])

[#86]: https://github.com/studiometa/playground/pull/86

## 0.4.2 - 2026-11-16

### Dependencies

- Update weareikko/changelog action to v0.1.3 ([#95])

[#95]: https://github.com/studiometa/playground/pull/95

## 0.4.1 - 2026-11-16

### Dependencies

- Update dependency concurrently to v9.2.5 ([#91])

[#91]: https://github.com/studiometa/playground/pull/91

## v0.4.0 - 2026.08.28

### Changed

- ⚠️ Migrate the front-end to `@studiometa/js-toolkit` v4 (`^4.0.0-alpha.1`, published on the `next` dist-tag). The shipped shell called `createApp()`, which v4 removed, so any consumer already on v4 got `TypeError: createApp is not a function` before the playground rendered anything. Registration is now `registerComponent(Playground)`, and the page template declares `data-component="Playground"` on `<body>` so an instance exists because its element is in the document. Consumers must be on js-toolkit v4 ([#79](https://github.com/studiometa/playground/pull/79))
- ⚠️ `createPlayground()` no longer returns an application object — v4 has none. It configures the playground and registers the root component ([#79](https://github.com/studiometa/playground/pull/79))
- ⚠️ Coordination between the root component and the editors no longer relies on mount order. v4 gives no ordering guarantee between a parent and its children, so `Playground` watches `EditorVisibility`, `Editors` and `Iframe` with `$watchChildren()` and pushes the editor visibility onto every instance it sees, including the ones that mount after it. `Resizable` watches its `ResizableSync` children the same way, and reaches the nearest one from a cursor with `$closest()` ([#79](https://github.com/studiometa/playground/pull/79))
- ⚠️ `HtmlEditor`, `ScriptEditor` and `StyleEditor` declare their own `config.name`. They used to inherit `Editor`'s, which v4 would have registered under the wrong `data-component` token ([#79](https://github.com/studiometa/playground/pull/79))
- Editing the script now rebuilds the preview's JavaScript realm. v4 registers a component class under its name once and ignores a second registration of the same name, so re-running an edited script in the same realm kept the author's first version of every class — the editor looked dead. The reload button resets the realm for the same reason ([#79](https://github.com/studiometa/playground/pull/79))
- Editors dispose their Monaco instance and drop their theme subscription when they unmount, through the cleanup `mounted()` returns. v3 had no teardown at all ([#79](https://github.com/studiometa/playground/pull/79))

### Fixed

- Clear the `is-resizing` state from the drag service rather than from a `pointerup` bound to the handle. A pointer released away from the handle never delivered that event, so the class stayed and `is-resizing:pointer-events-none` left the preview iframe unclickable ([#79](https://github.com/studiometa/playground/pull/79))
- Register the preview's import map once per document instead of once per rebuild, which reported one console warning per overlapping specifier ([#79](https://github.com/studiometa/playground/pull/79))
- `ResizableSync.set()` writes to `style.width` / `style.height` rather than to non-existent `width` / `height` element properties, so a synchronised panel keeps its measured size ([#79](https://github.com/studiometa/playground/pull/79))

## v0.3.14 - 2026.08.10

### Fixed

- Write the virtual HTML/style/script loader modules at the package's resolved on-disk root, fixing `Package path ./<name>-loader.js is exported from package ... but no valid target file was found` on webpack 5.109+ ([#77](https://github.com/studiometa/playground/pull/77), [d0c924a](https://github.com/studiometa/playground/commit/d0c924a))
- Load `esbuild-wasm` from esm.sh at runtime instead of bundling it, fixing the broken `wasmURL` that stopped the preview from running the compiled script on webpack 5.109+, and keeping the ~11 MB wasm out of consumer bundles ([#78](https://github.com/studiometa/playground/pull/78), [89b55ae](https://github.com/studiometa/playground/commit/89b55ae))

## v0.3.13 - 2026.08.06

### Fixed

- Rewrite relative `.js` imports to `.d.ts` inside emitted declaration chunks of self-hosted dependencies. rolldown-plugin-dts writes cross-chunk type imports with a `.js` extension, but declaration chunks are content-hashed independently from the JS chunks, so `./Foo-<hash>.js` never existed on disk (only `./Foo-<hash>.d.ts` did) — the editor's LSP fetched the dead `.js` URL and type resolution broke for code-split subpaths

## v0.3.12 - 2026.08.06

### Added

- Auto-detect a dependency's export subpaths via the new `subpaths` option on `DependencyConfig`. For esm.sh dependencies, `subpaths: true` reads the package's `package.json` `exports` (disk `node_modules` first, npm registry fallback) and adds each subpath to the import map as its own esm.sh URL, while `subpaths: ['./utils']` uses an explicit list. For local self-hosted dependencies, `subpaths: true` derives the multi-entry code-split `entries` from `exports` (each subpath maps to its `.ts` target), and is ignored when an explicit `entries` map is set ([#75](https://github.com/studiometa/playground/pull/75), [5c0c244](https://github.com/studiometa/playground/commit/5c0c244))
- Support multiple entry points for a single self-hosted dependency via the new `entries` map on `DependencyConfig`. All subpaths of a workspace package (e.g. a barrel `.` and a lazy `./manifest`) are built together in one code-split tsdown build, so modules shared between entries are emitted once as a shared chunk and referenced by every entry — a single runtime instance, eliminating the singleton/identity hazard of bundling each subpath separately ([#74](https://github.com/studiometa/playground/pull/74))

## v0.3.11 - 2026.08.01

### Fixed

- Emit code-split self-hosted dependency chunks without filename collision — a dependency that uses a dynamic `import()` no longer aborts the webpack build with `Conflict: Multiple assets emit different content to the same filename static/deps/<specifier>/index.js` ([#73](https://github.com/studiometa/playground/pull/73), [39fbb2c](https://github.com/studiometa/playground/commit/39fbb2c))

## v0.3.10 - 2026.07.27

### Fixed

- Pin the TypeScript compiler used by modern-monaco's editor worker to the 6.x line, fixing the worker failing to load since the TypeScript 7 release ([#72](https://github.com/studiometa/playground/pull/72), [d89092b](https://github.com/studiometa/playground/commit/d89092b))

## v0.3.9 - 2026.07.27

### Fixed

- Resolve the opaque `about:srcdoc` base in the preview iframe so `new URL('/some-path', window.location.href)` no longer throws `Invalid URL` ([#71](https://github.com/studiometa/playground/pull/71), [c04bca9](https://github.com/studiometa/playground/commit/c04bca9))

## v0.3.8 - 2026.04.03

### Fixed

- Watch local dependency source files in dev/watch mode — changes now trigger webpack rebuilds ([#70](https://github.com/studiometa/playground/pull/70), [0c08ef0](https://github.com/studiometa/playground/commit/0c08ef0))

## v0.3.7 - 2026.04.01

### Added

- Add typed `esmSh` option to `DependencyConfig` for controlling esm.sh query parameters per dependency (e.g. `{ bundle: false }` to prevent singleton duplication) ([#69](https://github.com/studiometa/playground/pull/69), [e06c5b6](https://github.com/studiometa/playground/commit/e06c5b6))

### Fixed

- Disable esm.sh bundling for `@studiometa/js-toolkit` in demo to fix singleton service duplication ([#69](https://github.com/studiometa/playground/pull/69), [a5e5e83](https://github.com/studiometa/playground/commit/a5e5e83))

## v0.3.6 - 2026.03.23

### Added

- **playground-preview:** Support dynamically injected `<script type="playground/...">` children via `MutationObserver`, enabling framework compatibility (Vue, Svelte, etc.) ([#66](https://github.com/studiometa/playground/pull/66), [f1c21b1](https://github.com/studiometa/playground/commit/f1c21b1))

### Fixed

- **playground-preview:** Fix iframe `load` event not firing on hash-only URL changes, which left the loader visible indefinitely ([#66](https://github.com/studiometa/playground/pull/66), [f1c21b1](https://github.com/studiometa/playground/commit/f1c21b1))

### Changed

- Switch playground-preview tests from happy-dom to real browser via `@vitest/browser` + Playwright for reliable `IntersectionObserver`, `MutationObserver`, and iframe behavior ([#66](https://github.com/studiometa/playground/pull/66), [f2477dc](https://github.com/studiometa/playground/commit/f2477dc))
- Include `@studiometa/playground-preview` in compressed size analysis and root `build` script ([#66](https://github.com/studiometa/playground/pull/66), [a34fed6](https://github.com/studiometa/playground/commit/a34fed6))
- Add `codecov.yml` with per-package project coverage targets ([#66](https://github.com/studiometa/playground/pull/66), [33cbbb6](https://github.com/studiometa/playground/commit/33cbbb6))

## v0.3.5 - 2026.03.25

### Changed

- Rework publish workflow: split into test + publish jobs, add prerelease support, switch to `ncipollo/release-action` ([#63](https://github.com/studiometa/playground/pull/63), [7455f8b](https://github.com/studiometa/playground/commit/7455f8b))
- Align tests workflow with publish workflow conventions: `npm ci`, consistent naming, build playground-preview ([#63](https://github.com/studiometa/playground/pull/63), [d69f1f8](https://github.com/studiometa/playground/commit/d69f1f8))
- Replace `export-size-action` with `preactjs/compressed-size-action` ([#63](https://github.com/studiometa/playground/pull/63), [806fa6f](https://github.com/studiometa/playground/commit/806fa6f))
- Switch from git-flow to trunk-based workflow with single `main` branch ([b192f37](https://github.com/studiometa/playground/commit/b192f37))

### Added

- Add `@studiometa/playground-preview` to publish workflow ([#63](https://github.com/studiometa/playground/pull/63), [bd3721c](https://github.com/studiometa/playground/commit/bd3721c))

## v0.3.4 - 2026.03.12

### Changed

- Move import map `publicPath` prefixing into `PlaygroundDependenciesPlugin`, automatically inferring it from webpack's `output.publicPath` ([#61](https://github.com/studiometa/playground/pull/61), [fe758c0](https://github.com/studiometa/playground/commit/fe758c0))

### Fixed

- Fix TypeScript error by accepting function type for webpack `output.publicPath` ([#61](https://github.com/studiometa/playground/pull/61), [319ec0b](https://github.com/studiometa/playground/commit/319ec0b))

## v0.3.3 - 2026.03.10

### Fixed

- Fix subpath import resolution for esm.sh URLs (e.g. `@studiometa/js-toolkit/utils` now correctly resolves to `esm.sh/@studiometa/js-toolkit@x.y.z/utils`) ([#58](https://github.com/studiometa/playground/pull/58), [2f6994f](https://github.com/studiometa/playground/commit/2f6994f))
- Fix version lookup for subpath imports using the package name instead of the full specifier ([#58](https://github.com/studiometa/playground/pull/58))
- Reject bare npm package names as `source` values with a warning and esm.sh fallback — `source` now only supports local file paths/globs ([#58](https://github.com/studiometa/playground/pull/58))
- Fix bundle duplication by auto-externalizing import map specifiers in self-hosted builds ([#58](https://github.com/studiometa/playground/pull/58))

## v0.3.2 - 2026.03.10

### Added

- Add `publicPath` option to `playgroundPreset()` for self-hosted dependency paths, with automatic inference from webpack's `output.publicPath` ([#55](https://github.com/studiometa/playground/pull/55), [a2784d2](https://github.com/studiometa/playground/commit/a2784d2))
- Add `@studiometa/playground-preview` web component package for embedding playground previews anywhere ([#53](https://github.com/studiometa/playground/pull/53), [9e2d52c](https://github.com/studiometa/playground/commit/9e2d52c))

## v0.3.1 - 2026.03.10

### Added

- Add declarative `dependencies` option to `playgroundPreset()` for managing script editor packages with esm.sh resolution and self-hosted bundling via tsdown ([#50](https://github.com/studiometa/playground/pull/50))
- Add `_headers` file generation for `x-typescript-types` (Cloudflare Pages / Netlify) ([#50](https://github.com/studiometa/playground/pull/50))
- Add CI test job with vitest and Codecov coverage ([#50](https://github.com/studiometa/playground/pull/50))

### Fixed

- Fix relative import map URLs not resolving to absolute URLs for TypeScript LSP ([#49](https://github.com/studiometa/playground/pull/49))

## v0.3.0 - 2026.03.10

### Changed

- ⚠️ Replace `monaco-editor` with `modern-monaco` for built-in LSP, auto `.d.ts` fetching, Shiki syntax highlighting, and no webpack plugin needed ([#43](https://github.com/studiometa/playground/pull/43))
- ⚠️ Replace `eslint` with `oxlint` ([#44](https://github.com/studiometa/playground/pull/44))
- Update dependencies ([#45](https://github.com/studiometa/playground/pull/45))

### Added

- Add `htmlLanguage` preset option to support HTML-superset template languages (Twig, Liquid, Blade, Handlebars, etc.) in the HTML editor ([#43](https://github.com/studiometa/playground/pull/43))

## v0.2.1 - 2025.10.17

### Added

- Add support for auto-types in the script editor ([#37](https://github.com/studiometa/playground/pull/37), [0a3a495](https://github.com/studiometa/playground/commit/0a3a495))

## v0.2.0 - 2025.10.16

### Added

- Add support for embedding display ([#35](https://github.com/studiometa/playground/pull/35), [8b1c825](https://github.com/studiometa/playground/commit/8b1c825))
- Add support for switching theme from the URL only ([#35](https://github.com/studiometa/playground/pull/35), [beb4cf8](https://github.com/studiometa/playground/commit/beb4cf8))

### Changed

- ⚠️ Upgrade playground Tailwind version to v4 ([#35](https://github.com/studiometa/playground/pull/35), [15fb7d2](https://github.com/studiometa/playground/commit/15fb7d2))
- Improve default values for the playground demo ([#35](https://github.com/studiometa/playground/pull/35), [2704848](https://github.com/studiometa/playground/commit/2704848))
- Improve UI ([#35](https://github.com/studiometa/playground/pull/35))
- Improve load performance ([#35](https://github.com/studiometa/playground/pull/35), [229d3ad](https://github.com/studiometa/playground/commit/229d3ad))
- Improve layout shifts on load ([#35](https://github.com/studiometa/playground/pull/35), [e1b8430](https://github.com/studiometa/playground/commit/e1b8430))
- Always update style even if empty ([#35](https://github.com/studiometa/playground/pull/35), [11fd53f](https://github.com/studiometa/playground/commit/11fd53f))
- Reduce layout shifts on load ([#35](https://github.com/studiometa/playground/pull/35), [db85a5d](https://github.com/studiometa/playground/commit/db85a5d))
- Switch to more neutral color scheme ([#35](https://github.com/studiometa/playground/pull/35), [ea7d180](https://github.com/studiometa/playground/commit/ea7d180))
- Update dependencies ([dc8bc36](https://github.com/studiometa/playground/commit/dc8bc36))

### Fixed

- Fix style update ([#35](https://github.com/studiometa/playground/pull/35), [2d6196d](https://github.com/studiometa/playground/commit/2d6196d))
- Fix script update ([#35](https://github.com/studiometa/playground/pull/35), [d299aaf](https://github.com/studiometa/playground/commit/d299aaf))

## v0.1.5 - 2024.11.18

### Changed

- Update dependencies ([60cef7b](https://github.com/studiometa/playground/commit/60cef7b), [8ffba5d](https://github.com/studiometa/playground/commit/8ffba5d), [3f47162](https://github.com/studiometa/playground/commit/3f47162), [9adc03e](https://github.com/studiometa/playground/commit/9adc03e), [22f15fe](https://github.com/studiometa/playground/commit/22f15fe), [f139277](https://github.com/studiometa/playground/commit/f139277), [6c88ecf](https://github.com/studiometa/playground/commit/6c88ecf), [e427cfd](https://github.com/studiometa/playground/commit/e427cfd), [f93ab86](https://github.com/studiometa/playground/commit/f93ab86))

### Fixed

- Fix GitHub actions for main ([7ab645d](https://github.com/studiometa/playground/commit/7ab645d))

## v0.1.4 - 2024.08.05

### Fixed

- Fix compatibility with [@studiometa/js-toolkit](https://github.com/studiometa/js-toolkit) v3.0.0-alpha.6 ([#3](https://github.com/studiometa/playground/pull/3), [43c216d](https://github.com/studiometa/playground/commit/43c216d))
- Fix an error where the export were not found ([#3](https://github.com/studiometa/playground/pull/3), [4f1d20a](https://github.com/studiometa/playground/commit/4f1d20a))

### Changed

- Update dependencies ([#3](https://github.com/studiometa/playground/pull/3), [350c1a6](https://github.com/studiometa/playground/commit/350c1a6))

## v0.1.3 - 2024.07.11

### Added

- Add a reload button ([b5f3811](https://github.com/studiometa/playground/commit/b5f3811))

## v0.1.2 - 2024.07.11

### Fixed

- Fix build ([9d7973b](https://github.com/studiometa/playground/commit/9d7973b))
- Fix production build config ([a63eb38](https://github.com/studiometa/playground/commit/a63eb38))

### Changed

- Improve responsive layout ([1df4cdf](https://github.com/studiometa/playground/commit/1df4cdf))

## v0.1.1 - 2024.07.10

### Fixed

- Fix an error where uninitialized variables were accessed ([1eb2128](https://github.com/studiometa/playground/commit/1eb2128))
- Fix dark theme ([23538b7](https://github.com/studiometa/playground/commit/23538b7))

### Changed

- Update dependencies ([1b60675](https://github.com/studiometa/playground/commit/1b60675))
- Update dev Node version ([8b82c52](https://github.com/studiometa/playground/commit/8b82c52))

## v0.1.0 - 2024.04.17

### Fixed

- Add a main property ([f6e57c4](https://github.com/studiometa/playground/commit/f6e57c4))

### Changed

- ⚠️ Update @studiometa/js-toolkit to v3.0.0-alpha.3 ([050a41a](https://github.com/studiometa/playground/commit/050a41a))
- ⚠️ Update dependencies ([cc8fcd8](https://github.com/studiometa/playground/commit/cc8fcd8))

## v0.0.3 - 2024.02.13

### Fixed

- Fix publish action ([c17534a](https://github.com/studiometa/playground/commit/c17534a))

## v0.0.2 - 2024.02.12

### Changed

- Fix publish action ([39ebaaa](https://github.com/studiometa/playground/commit/39ebaaa))

## v0.0.1 - 2024.02.12

### Changed

- Improve publish action ([ec9bb1d](https://github.com/studiometa/playground/commit/ec9bb1d))

## v0.0.0 - 2024.02.12

First release 🎉

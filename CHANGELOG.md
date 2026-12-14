# Changelog

## [Unreleased] — from ca10794 to f5a486b (2026-12-14)

### Added
- `webpack audit` command: prints an `npm audit` report for the engine and the theme's project modules without changing anything.
- `--react` / `--no-react` option (`WEBPACK_REACT`) to compile JSX using the Babel React preset (off by default).
- CSS `url()`s that point at missing files are left as they are, with a warning, instead of failing the build.
- Opt-in `--vue` flag (`WEBPACK_VUE=yes`) to compile Vue 3 single file components. The theme needs `vue` ^3 in its own packages.
- `--runtime` / `--no-runtime` option (`WEBPACK_RUNTIME_CHUNK`) to emit webpack's runtime as a separate `runtime.js`.
- `hot`, `watch` and `build` now install missing `node_modules` automatically, so a fresh checkout builds without a manual `install`.

### Changed
- Defaults changed: jQuery is no longer included in the bundle, and no separate `runtime.js` is produced (the runtime is inside `app.js`).
- `install` now reports audit results for each folder and never stops on audit problems.
- Browserslist database update now runs in the engine folder.
- Upgraded to Babel 8 and Webpack Encore 7; the webpack config now returns a promise. jQuery 4 uses its UMD build when included.
- `sunnysideup/webpack_requirements_backend` is now a required package rather than a suggestion.
- The theme entry check now respects `--js`.
- Production builds minify CSS with Lightning CSS (Encore 7 has no default CSS minifier).
- README updated to match.

### Fixed
- New `--css-minify` / `--no-css-minify` option (`WEBPACK_CSS_MINIFY`, default `yes`). Lightning CSS 1.33 breaks `:nth-child(7n+1)` (becomes `7n1`) inside unknown at-rules such as Tailwind's `@screen`, so themes that run Tailwind in a later PostCSS step should build with `--no-css-minify`.
- With `--react`, production builds no longer call `jsxDEV()` (undefined in React's production runtime, so React apps failed to mount). The Babel React preset now uses the development runtime only for `watch` / `hot`.

### Removed
- jQuery is no longer bundled by default.

### Security
- Security: dependency updates and hardened tooling.

### Notes
- Themes that relied on global `$`/`jQuery` or loaded `runtime.js` need `--jquery` / `--runtime` (or the matching `WEBPACK_*` variables) after upgrading.
- The Babel and Encore major upgrades should be checked with a full production build.

## [Unreleased] — from 41e1f5a to ca10794 (2026-11-29)

### Added
- A single `webpack` command (`install`, `hot`, `watch`, `build`) replaces the four separate helper scripts. Options are normal flags (`--theme`, `--js`, `--css`, `--editor`, `--dist`, `--node-dir`, `--jquery`/`--no-jquery`). If no theme is given, the first folder under `themes/` with `src/main.js` is used.
- `webpack hot` runs the dev-server with CSS hot-reloading. Bundles are written to the theme's `dist/` folder, so templates use the same URLs as production. The HMR socket URL is derived from `SS_BASE_URL` in `.env` and can be proxied through Apache at `/ws`. `--no-hmr` gives a full page reload instead.
- The script uses nvm's node automatically when nvm is installed.
- The build config now stops with a clear message when the theme folder or the JS/CSS entry files are missing.
- Example theme templates (`Page.ss`, `Layout/Page.ss`) were added.
- The README was rewritten with full usage, options, hot-reload setup and template-inclusion guidance.

### Changed
- Build options are now read from `WEBPACK_*` environment variables (legacy `npm_config_*` still works). This is needed because npm 12 rejects unknown `--flags` on `npm run`.
- jQuery is no longer included in the bundle by default. Use `--jquery` to include it.
- Dev builds now write separate `.map` source-map files. Terser strips `console.*` calls only in production builds.
- Module resolution looks in the theme's `my_node_modules` first, then falls back to the standard `node_modules`.
- `install` also runs `npm audit fix` (without aborting on leftover issues) and refreshes the browserslist database.
- The SilverStripe framework suggestion now includes `^6.0`.
- The example theme files are now commented-out examples and use jQuery 4.

### Removed
- The `webpack-install`, `webpack-dev`, `webpack-watch` and `webpack-build` scripts. Use `webpack install|hot|watch|build`.
- The `webpack-watch-files-plugin` and `path` npm packages, and the old example bash scripts.

### Dependencies
- npm: `babel-loader` ^9 → ^10 (**major**), `webpack-cli` ^5 → ^6 (**major**), `jquery` ^3 → ^4 (**major**), `@symfony/webpack-encore` ^5 → ^5.3.1, `sass-loader` * → ^16.0.7.
- Added an override of `serialize-javascript` to ^7.0.3 (security audit fix) and an `allowScripts` entry for `@parcel/watcher`.
- Removed: `path`, `webpack-watch-files-plugin`.

### ⚠️ Review carefully
- **Removed commands:** `bin/webpack-install`, `-dev`, `-watch` and `-build` are gone. Any scripts, CI or docs that call them will break. The new entry is `vendor/bin/webpack`.
- **npm `--theme_dir=` style no longer works on npm 12.** Use `WEBPACK_THEME_DIR`.
- **jQuery behaviour:** jQuery is excluded by default in the new command, and jQuery 4 drops some legacy APIs. Themes relying on a global `$` may break.
- **Major upgrades:** babel-loader 10, webpack-cli 6 and jQuery 4 may change build output or behaviour. Rebuild and test.
- **Hot reload needs Apache config:** `webpack hot` needs `mod_proxy_wstunnel` and a `/ws` proxy rule.
- **Install side effects:** `webpack install` now runs `npm audit fix`, which may change installed dependency versions.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.

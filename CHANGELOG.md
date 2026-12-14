# Changelog

## [Unreleased] — from ca10794 to f5a486b (2026-12-14)

### Added
- `webpack audit` command: prints an `npm audit` report for the engine and the theme's project modules without changing anything.
- `--runtime` / `--no-runtime` options (`WEBPACK_RUNTIME_CHUNK`) to emit webpack's runtime as a separate `runtime.js`.
- `--react` / `--no-react` options (`WEBPACK_REACT`) to compile JSX using the Babel React preset.
- `hot`, `watch` and `build` now install missing `node_modules` automatically.

### Changed
- `webpack install` now runs `npm install` and `npm audit fix` for the engine and project modules, then prints an audit report. Audit problems never stop the install.
- Defaults changed: jQuery is now excluded from the bundle unless `--jquery` is passed, and `runtime.js` is no longer emitted unless `--runtime` is passed (the bootstrap code lives in `app.js`).
- The browserslist update now runs in the engine folder.
- `composer.json` now requires `sunnysideup/webpack_requirements_backend`.
- README retitled and updated for the new commands and options.

### Dependencies
- Babel upgraded 7 -> 8 (MAJOR), `@symfony/webpack-encore` 5 -> 7 (MAJOR); `@babel/preset-react` 8 added; `css-what` override added.
- `webpack.config.js` adapted to Encore 7 (asynchronous config, JS minimizer API).

### Notes
- Changing the jQuery and runtime defaults can break themes that relied on the old behaviour; set the options explicitly and rebuild.
- The breaking-changes doc says none were found, despite these default changes.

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

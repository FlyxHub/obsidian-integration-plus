# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The Obsidian plugin "Confluence Integration Plus" (manifest id `confluence-integration-plus`, author Flyx) publishes vault notes to Confluence Cloud as Atlassian Document Format (ADF) and pulls Confluence edits back. It is a fork of "Confluence Integration" (`confluence-integration`) from the `markdown-confluence/markdown-confluence` monorepo: `src/` was ported from `packages/obsidian` at release 7.0.0 (commit `d40afb8`) and updated to 7.0.1 (commit `39192f0`) and rebuilt as a standalone npm project. Versioning restarted at 1.0.0 under the new ID. Don't present the plugin as the original anywhere (manifest, package.json, UI text, README), but keep the attribution and Atlassian copyright notices in the README's "Credits and license" section, which Apache 2.0 and Obsidian's fork policy require. `main.ts` imports the original plugin's `data.json` once (`LEGACY_PLUGIN_ID`) when this plugin has no settings. When pulling upstream library changes into `src/`, diff against upstream `packages/obsidian`, not this repo's history.

The working copy sits inside a test vault (`Plugin Testing/.obsidian/plugins/obsidian-integration-plus`), so Obsidian loads `main.js` straight from this folder.

## Commands

```bash
npm install
npm run dev          # esbuild watch -> ./main.js (inline sourcemaps); reload the plugin in Obsidian after each build
npm run build        # tsc --noEmit + minified production ./main.js
npm test             # Vitest, all src/**/*.test.ts
npx vitest run src/settings.test.ts          # one file
npx vitest run -t "moves a plaintext API"    # one test by name
npm run lint         # ESLint with eslint-plugin-obsidianmd over src and package.json
npm run fmt          # Prettier (tabs, width 100)
```

- Node 24.15+. `main.js` is gitignored; ship it only in releases, with `manifest.json` and `styles.css`.
- `main.js` must stay under 5 MB, the Obsidian Sync Standard limit; the community review warns above it. Check the size after dependency changes. `esbuild.config.mjs`'s `slimDependencies` plugin leaves out lib dependencies the plugin never runs (the lib bundles Effect's Node `FileSystem`, which serves only its CLI runtime, so `node:fs` imported from the lib becomes an empty module and `main.js` has no Node `fs`; and MathJax's unused default font). Re-check it on every lib upgrade.
- `effect` and `@effect/vitest` are pinned to `4.0.0-rc.112` to match the lib. A mismatched Effect prerelease fails at runtime with "Cannot find module effect/dist/...". Upgrade all of them together with `@markdown-confluence/*`. `overrides` also lifts `prosemirror-view`, which `@atlaskit/editor-prosemirror` pins exactly, past security advisory GHSA-c8x8-7fp4-3x9w; on each lib upgrade, drop the override once Atlaskit's pin is 1.42.3 or later. It also lifts `moment`, which the `obsidian` type package pins exactly, past a path traversal advisory fixed in 2.31.0 (types only; Obsidian supplies `moment` at runtime); drop it once `obsidian` pins 2.31.0 or later. It lifts `glob`, which the lib requires as `^13`, to 14.0.6 past an AbortSignal bypass advisory (the lib's CLI only; `main.js` doesn't contain it); drop it once the lib allows glob 14.0.2 or later. And it lifts `minimatch` under `eslint-plugin-n`, which `@microsoft/eslint-plugin-sdl` pins exactly, past GHSA-g3hv-75wg-m249 and GHSA-3924-r96c-gp9w (lint only); drop it once `eslint-plugin-obsidianmd` brings in eslint-plugin-n 17.22 or later.
- `npm version <x>` runs `version-bump.mjs`, which copies the version into `manifest.json` and records it in `versions.json` with the current `minAppVersion`.
- `tsconfig.json` includes the tests, so `npm run typecheck` and ESLint's type-aware rules cover them.
- Test files can't import runtime values from `obsidian` (the package ships only types), so keep testable logic in modules that import `obsidian` as `import type` (see `settings.ts`).

## Git workflow

After making changes, commit them and push the feature branch to `origin` without waiting to be asked. That doesn't cover merging or releasing: merge into `main`, or push a version tag, only when the user explicitly asks for it. A request to merge isn't a request to release. Stage files by path, never with `git add -A` or `git add .`, and check `git status` before committing: this folder is a live plugin install, so it also holds runtime data (`data.json`, and `sync/` with copies of Confluence page content). Neither may ever be committed; the repository is public. Run `npm run typecheck`, `npm run lint`, `npm run fmt:check -- --end-of-line auto` and `npm test` first, and say so if any fail. (The flag ignores the CRLF line endings that Git for Windows checks out; without it, almost every file fails.) Work on a feature branch rather than `main`; push new branches with `git push -u origin <branch>`. After merging a feature branch into `main` and pushing `main`, delete the branch locally (`git branch -d <branch>`) and on `origin` (`git push origin --delete <branch>`).

## Versioning

Keep version numbers current with every change. The version lives in `package.json`, `package-lock.json`, `manifest.json` and `versions.json`; `src/versions.test.ts` fails if they disagree, if `versions.json` lacks the current version with the current `minAppVersion`, or if `CHANGELOG.md` has no heading for it.
- Record every user-visible change in `CHANGELOG.md` under the current version's heading. While that version is unreleased (heading says "(unreleased)"), keep adding to it.
- The major version stays at 1. Use `1.X.0` (`npm version minor`) for major feature updates, and also for breaking changes such as raising `minAppVersion` or changing settings or stored data. Use `1.X.Y` (`npm version patch`) for minor updates and fixes. Never run `npm version major`.
- Once a version has been released (its Git tag exists), the next change starts a new version: run `npm version minor|patch --no-git-tag-version` on the feature branch, which updates all four files without committing or tagging, and add a new "(unreleased)" heading to the changelog. If a later change on the same unreleased version needs a bigger bump (a feature after a fix), raise it before release.
- When the user asks for a release, merge into `main`, replace "(unreleased)" in the changelog heading with the date, and tag that commit with the exact version and no `v` prefix (`git tag -a 1.2.0 -m 1.2.0`). Push `main` and the tag. The `Release` workflow (`.github/workflows/release.yml`) then builds, attests and publishes the release with the changelog section as notes. Never create or upload release assets by hand, or they lose their attestations.
- If `minAppVersion` changes, update `versions.json` for the current version too.

## Documentation

Write user-facing docs, such as `README.md`, in the style of the [Google developer documentation style guide](https://developers.google.com/style): second person, present tense, active voice, sentence-case headings, serial commas, numbered steps for procedures, and `PLACEHOLDER` names that the text explains. The README is for users only: installing, setting up, and using the plugin, plus the Disclosures section, which must stay accurate. Developer setup, the test plan, and the release guide live in `CONTRIBUTING.md`; update it when scripts or the release process change.

## Architecture

Conversion, page-tree planning and Confluence API calls all live in `@markdown-confluence/lib`, which is built on Effect. The plugin supplies Obsidian implementations of the lib's services and the UI:

- `src/main.ts`: `ConfluencePlugin`. `onload` only loads settings and registers things. Each publish builds a fresh client and `Publisher` (`createPublisher`), so OAuth tokens and theme CSS are never cached. It then runs `publisher.publishEffect` through `runObsidianEffect`, which provides `MarkdownWorkspaceLive`, the Dataview source transformer, the settings layer and `ObsidianPlatformLive`. Enable/disable publishing reuses the lib's `shouldPublishMarkdownFile`, so the folder/tag/exclusion rules exist in one place. Frontmatter edits go through `fileManager.processFrontMatter`.
- `src/settings.ts`: settings type, defaults and `mergeSettings`. **Credentials never live in `data.json`.** The settings store only secret *names* (`apiTokenSecretName`, `clientSecretSecretName`). `withResolvedSecrets` fills in `atlassianApiToken`/`atlassianClientSecret` from `app.secretStorage` just before authenticating, and `toPersistedSettings` blanks them on every save. `migrateSecretsToStorage` moves plaintext values left by older versions on load. Use `plugin.resolvedSettings()` wherever credentials are needed, and never persist its result.
- `src/effects/ObsidianPlatform.ts`: implements Effect's `FileSystem`/`Path` services on top of the Vault API, so the lib reads notes and attachments, and writes `connie-page-id`/`connie-page-url`, through Obsidian. `realPath`, which the lib's content-root check uses, returns the vault path and doesn't follow symlinks (that would need Node `fs`).
- `ConfluencePlugin.authenticationClient` (in `main.ts`) + `src/desktopFetch.ts`: authenticated Confluence client. `desktopFetch` uses Node `https` to avoid CORS, rejects non-HTTPS URLs and refuses redirects so credentials can't be forwarded.
- `src/nodeRequest.ts`: the one Node HTTP(S) request used by `desktopFetch`, `krokiFetch`, `plantumlFetch` and the attachment downloader. It never follows redirects (a 3xx comes back with its `location`), allows plain HTTP only when asked (Kroki), and can cap the body size. Each caller applies its own redirect policy on top.
- `src/electronRenderers.ts`: Mermaid and LaTeX rendering in hidden Electron windows (`@electron/remote`), adapted from upstream `mermaid-electron-renderer`. Mermaid is Obsidian's own (`loadMermaid()`), not a bundled copy, which keeps `main.js` small; its configuration is restored after each render because Obsidian's notes share it. Mermaid runs in Obsidian, but each diagram is drawn in a window with a CSP and a private session that cancels every request except the page; the CSS goes in with `insertCSS` (Obsidian's `app.css` is copied from the loaded stylesheet), and `src/svgResources.ts` rejects SVG that could load anything, since published SVG is opened outside that window. Upstream 7.0.1 instead runs a bundled Mermaid inside the sandbox, which would push `main.js` over 5 MB.
- `src/mermaidStyles.ts`: theme CSS, snippets and Mermaid config for diagram rendering, loaded once per publish. `src/publishSelection.ts`: the enable/disable publishing rules. Shared helpers: `src/errors.ts`, `src/paths.ts`, `src/fences.ts` (fenced-code tracking for Markdown rewrites), and `src/frontmatterKeys.ts` (`connie-*` keys, taken from the lib's per-page config).
- `src/BrowserOAuth.ts`, `src/AtlassianOAuth.ts`, `src/OAuthCallback.ts`: OAuth sign-in (authorization code with PKCE, or device code) and token refresh, with tokens in SecretStorage. `OAuthCallback` runs a short-lived, hardened HTTP listener on 127.0.0.1. Treat changes here as security-sensitive and keep the tests passing. `BrowserOAuth` keeps the login step in one `Login` union (`status` is derived from it; `lastResult` holds the last outcome), and `selectSite` sets the site and the publish destination together.
- `src/imageEmbeds.ts` + `src/imageSize.ts`: a publish-time source transform (after callouts in `main.ts` `sourceTransformer`) that rewrites local image embeds to an explicit `WIDTHxHEIGHT`, which the lib turns into the media node's size. Images wider than `maxImageWidth` are scaled down, and a width-only size gets the matching height (the lib would keep the full height). Sizes come from the file header (`imageSize`, with EXIF rotation). Notes are never changed.
- `src/wikilinks.ts`: a source transform (between callouts and image embeds) that turns wikilinks to published notes into links to their Confluence pages, because the lib resolves wikilinks only among the notes in the same publish. `src/smartLinks.ts`: an ADF plugin that restores the `~` the lib drops from personal space keys in smart link URLs; without it, a page with such a link gets a new version on every publish.
- `src/markdownIt.ts`: patches `MarkdownIt.prototype.parse` in the bundled copy, because the lib rejects the `text_special` tokens that its callout rule leaves behind. `main.ts` imports it first. On each lib upgrade, remove it if the lib handles those tokens itself.
- `src/KrokiFetch.ts`, `src/DataviewTransformer.ts`: optional Kroki and PlantUML transports (Kroki refuses redirects; PlantUML requests carry only the diagram and follow up to 3 redirects, only within the server's own host), and publishing Dataview query results through Dataview's public API.
- `src/sync/`: pull (Confluence → Obsidian) and the pre-publish check, modeled on git pull/push.
  - `syncState.ts` stores a **base snapshot** per page (version, title, and the body converted to Markdown) in `<plugin dir>/sync/<pageId>.json`, recorded after every successful publish (`PullService.recordPublished`, called from `main.ts`) and pull. `recordPublished` records a page only when its last editor is the current user, so an edit saved right after the upload is merged by the next pull. A damaged JSON file throws instead of reading as missing.
  - `adfMarkdown.ts` `adfToMergeMarkdown` converts ADF block by block: readable Markdown when it re-parses to the same ADF, ignoring editor-only attributes like `localId`; otherwise an `adf` fence. The lib's own `lossless` mode fences almost everything on pages saved in Confluence's editor, so don't switch to it. Base and remote must always go through this same function, or every pull shows spurious changes. **Bump `MERGE_FORMAT` whenever its output for the same ADF changes**; snapshots in an older format are re-converted on the next pull, and the difference is merged into notes. Panels are emitted as callouts (`panelToCallout`), and every emitted block is checked with `publishesAs`, which applies the same publish-time callout normalization (`src/callouts.ts`) that `main.ts` `sourceTransformer` applies. It also neutralizes, in the ADF before conversion, code blocks that plugins execute or that query the vault (`dataviewjs`, `dataview`, and so on) and inline `$=` code, wherever they are; pulled content is attacker-controllable by anyone who can edit the page. Snapshots older than format 8 neutralized only top-level Markdown, so `pull.ts` passes their base through `neutralizeLegacyBase` before merging.
  - `pageLinks.ts` rewrites links to site pages that have notes into wikilinks (`[[Note|text]]`, `\|` in table rows), after the `publishesAs` check, since wikilinks don't parse back to the same ADF. `pull.ts` `convertPage` = `adfToMergeMarkdown` + `rewritePageLinks`; use it for every base, remote and import conversion, with a resolver built from linked notes (and planned imports). Snapshots record `unresolvedLinks`; a pull re-converts a note when any of them now has a note. Imports are planned for the whole tree before any note is written, so imported pages can link to each other.
  - `media.ts` `MediaSync` makes page attachments local files: `ensure(adf)` matches each media file ID to its attachment, reuses files the publisher uploaded from this vault (title `<md5 of path>-<name>`, and only when the file's content MD5 equals the attachment comment the publisher wrote; names alone are attacker-controllable), otherwise downloads (never files Obsidian opens as notes, or files without an extension) into `settings.imageFolder`, and stores fileId → path in `sync/media.json`. `resolver()` feeds `adfToMergeMarkdown`, which emits `![[file]]` for `mediaSingle`/`mediaGroup` without the round-trip check, including under list items (`listWithMedia` checks the rest of the list with a placeholder for each embed). Publishing (`recordPublished`) never downloads.
  - `attachmentDownload.ts`: Confluence answers downloads with a redirect to the media service, and the lib transport refuses redirects. The downloader wraps the transport's fetch for `/child/attachment/<id>/download` only, captures the redirect, and fetches it **without credentials**, over HTTPS, only from `*.atlassian.com`/`*.atlassian.net`, at most 100 MB. Keep those guarantees and their tests.
  - `merge.ts`: diff3 via `node-diff3` on note bodies with frontmatter split off; conflicts use `<<<<<<< Obsidian` / `>>>>>>> Confluence` markers, or take Confluence's lines with `preferRemote` (the `preferConfluenceOnConflict` setting), counted as `overwritten`. With no base, `mergeTwoWay` marks every difference and applies nothing.
  - `pull.ts` `PullService`: merges linked notes and imports new pages under the parent page, against the `ConfluenceRemote` and `PullVault` interfaces, so it's unit-tested with fakes (`pull.test.ts`). Imported file names come from remote titles and must go through `toNoteName`.
  - `publishGate.ts`: before publishing, blocks notes with conflict markers, notes that share a page ID with another published note, or with a remote version newer than their base. Notes whose remote version equals the base are "up to date", and `doPublish` republishes them with `forceOverwrite` if the lib refused because another user edited last, after checking again that the page is still at the base version. The lib's transformer hook can't be used for this, because one failing note aborts the whole publish. What happens to each note the publisher reported on is decided by `src/publishOutcome.ts` `classifyPublishResult`.
  - `noteStatus.ts`: the named sync states (`remoteStatus`, `localStatus`, `snapshotIsCurrent`) that the publish check, "Publish changes" and pull all decide from. Add a state there rather than comparing versions or fingerprints inline.
  - `fingerprint.ts`: "Publish changes" sends only notes whose fingerprint (text, path, embedded files' mtime/size, linked notes' page IDs, publish-relevant settings) differs from `SyncBase.localFingerprint`. Publishing records it for every uploaded note; a pull keeps it only if the note was in sync before and the merge had no conflicts, and imports start in sync. Notes with Dataview queries never get one. Bump `FINGERPRINT_FORMAT` when the inputs change.
  - `partialPublish.ts`: the lib publishes one note or all, and builds the page tree from the notes it's given (root = shared folder path; a folder without its folder note gets a generated page). `notesForPartialPublish` adds the folder notes on the way to each changed note, and a note that keeps the root, mirroring the lib's `TreeLocal.ts`; `partialWorkspace` narrows the lib's workspace to that set. **Re-check these rules on every lib upgrade**, or pages can move or folder pages be overwritten. `main.ts` runs the publish gate on the whole set, turns off `forceOverwrite` and `orderPages` for partial runs, and hides the folder notes' results.
  - `confluenceRemote.ts` wraps the lib client; child listing and batch version reads use raw `client.sendRequest` to `/wiki/api/v2/...`, as the lib itself does.
- `src/ConfluenceSettingTab.ts` (with the OAuth browser sign-in section in `src/BrowserLoginSettings.ts`) describes each setting once as a `SettingRow` (`src/settingRows.ts`): `getSettingDefinitions()` turns them into `render` definitions on Obsidian 1.13+, which makes them searchable, and `display()` renders the same rows on older versions. After a change that adds or removes rows, call `redisplay()` (`update()` on 1.13+), never `display()`. Other UI: `src/CompletedModal.ts`, `src/ConfluencePerPageForm.ts` and `src/sync/PullResultsModal.ts`. The modals build their DOM with `createEl` and empty `contentEl` in `onClose`. The per-page form is generated from the lib's `ConfluencePageConfig.conniePerPageConfig`. Styles live in `styles.css` and use Obsidian CSS variables.

## Obsidian plugin rules

All new and changed code must follow these rules. They come from Obsidian's Plugin guidelines, Submission requirements, Developer policies, the plugin self-critique checklist, and the lifecycle, load-time and SecretStorage guides. WebFetch on docs.obsidian.md often returns "Not Found". To re-check a rule, fetch the source markdown from `https://raw.githubusercontent.com/obsidianmd/obsidian-developer-docs/main/en/<path>.md`, for example `Plugins/Releasing/Plugin guidelines` or `Community directory/Developer policies` (URL-encode spaces). Check the `@since` tags in `obsidian.d.ts` before using an API, and raise `minAppVersion` in `manifest.json` when you depend on something newer.

### API usage
- Use `this.app`. Never use the global `app` or `window.app`.
- Workspace: use `workspace.getActiveViewOfType(MarkdownView)` or `workspace.activeEditor?.editor`. Never use `workspace.activeLeaf`.
- Frontmatter: always write it with `app.fileManager.processFrontMatter`. Never parse or rewrite YAML by hand.
- File edits: to change the active note, use the `Editor`. For background edits, use `vault.process`. Never use `vault.modify`. To delete, use `fileManager.trashFile`, not `vault.delete`.
- Prefer the Vault API (`vault.read`/`cachedRead`/`readBinary`) over `vault.adapter`. The adapter is acceptable only for paths the vault doesn't index, such as the config directory.
- Never hardcode `.obsidian`. Use `this.app.vault.configDir`.
- Look files up with `vault.getFileByPath`, `getFolderByPath` or `getAbstractFileByPath`. Don't loop over `getFiles()` to find one path.
- Pass every user-supplied or constructed vault path through `normalizePath()`. When comparing folder prefixes, compare against `folder + "/"` so that `Docs` doesn't match `Docs-archive`.
- Check with `instanceof` (`TFile`, `TFolder`, `FileSystemAdapter`) before narrowing a type. Don't use `as any`.
- Plugin data is stored only through `loadData()`/`saveData()`, and always via `toPersistedSettings`.
- Never use browser `fetch` or axios for remote calls (CORS). Confluence and OAuth requests go through `desktopFetch`, Kroki through `krokiFetch` and PlantUML through `plantumlFetch`. They use Node `https`, because they need abort signals and control over redirects, which `requestUrl` doesn't support: `desktopFetch` and `krokiFetch` refuse redirects, and `plantumlFetch` follows them only within the server's own host. Keep those guarantees in any new transport, or use `requestUrl`.
- If you need `moment`, import it from `obsidian`.

### Secrets
- Credential settings must use `SecretStorage` and `SecretComponent`, added with `Setting.addComponent`. The setting stores only the secret's *name*; read the value with `this.app.secretStorage.getSecret(name)`, which can return `null`. See `settings.ts`.
- Never log credentials, request headers or whole request objects.

### Lifecycle and performance
- `onload` should only register things: commands, the settings tab, the ribbon icon, events. Put expensive or I/O work (reading theme CSS, `loadMermaid()`, building clients) in `workspace.onLayoutReady()`, or better, do it lazily when a publish starts.
- Register vault events such as `vault.on('create')` inside `onLayoutReady`, because Obsidian fires `create` for every file during startup.
- Register every listener and timer through `registerEvent`, `registerDomEvent` or `registerInterval`, or clean it up yourself in `onunload`. Don't detach leaves in `onunload`.
- Custom views: register with `() => new View()` and don't keep a reference to the view. Find open views with `getLeavesOfType`, and support deferred views.
- Release builds must be production builds and minified. `esbuild.config.mjs` already minifies.

### Commands
- Choose the callback type by when the command can run: `callback` (always), `checkCallback` (only under conditions; return `false` while `checking` if it can't run), `editorCallback`/`editorCheckCallback` (needs an active Markdown editor).
- Don't set default hotkeys. Don't put the plugin ID in command IDs or the plugin name in command names; Obsidian adds both.
- Command names use sentence case.

### UI
- Use sentence case for all UI text: setting names, descriptions, command names, buttons, notices.
- The settings tab has no top-level heading (no `h2` with the plugin name). Add section headings only when there is more than one section, create them with `new Setting(el).setName(...).setHeading()`, and don't put "settings" or "options" in them.
- Never use `innerHTML`, `outerHTML` or `insertAdjacentHTML`. Build elements with `createEl`, `createDiv` and `createSpan`, and clear them with `el.empty()`.
- No styling from JS or inline `style=`. Use CSS classes in a `styles.css` file built from Obsidian CSS variables (`var(--text-normal)`, `var(--background-modifier-error)`, and so on), and don't override core Obsidian classes.

### Code style
- Use `const`/`let` (never `var`) and `async`/`await` instead of `.then()` chains. Don't add module-level mutable globals.
- Log only errors. Remove debug `console.log`s before committing.
- Formatting is Prettier with tabs. Every `eslint-disable` needs a `-- reason` description (enforced). Commit messages use Conventional Commits (`fix: …`, `feat(pull): …`).

### Manifest, repo and policy
- `isDesktopOnly: true` must stay because the plugin uses Electron for Mermaid rendering.
- Set `minAppVersion` to the oldest Obsidian version the APIs in use actually support.
- `description`: at most 250 characters, begins with a verb ("Publish notes to…", not "This plugin allows…"), ends with a period, no emoji, correct capitalization (Obsidian, Markdown, Confluence).
- Keep `fundingUrl` only if donations are accepted. Keep the LICENSE file (Apache 2.0) and credit the original authors, since this is a fork.
- Don't commit `main.js`; it belongs only on releases. Commit `package-lock.json`.
- Policy: no client-side telemetry, no obfuscation, no self-updating, and keep dependencies to a minimum. Keep the README's Disclosures section accurate whenever network use, the local OAuth listener, or files read outside notes change.

### Known deviations in the current code
These are deliberate; keep them unless the reason no longer applies.
- `mermaidStyles.ts` `readConfigCss` uses `vault.adapter`, because the Vault API doesn't index the config directory. Path segments come from app config and are checked before joining.
- `mermaidStyles.ts` `getVaultConfig` uses the undocumented `vault.getConfig` to find the active theme and snippets, behind a typed optional accessor.
- `ObsidianPlatform.writeFileString` replaces whole files with `vault.process`, because the lib computes the new content. It is not a read-modify-write inside `process`.
- `eslint.config.mjs` turns off `no-nodejs-modules` (desktop-only). It also relaxes the `no-unsafe-*` rules in tests. The OAuth modules use `window.setTimeout`, so their tests stub `window` with Node's timers.
- `main.ts` `readLegacySettings` reads the original plugin's `data.json` with `vault.adapter`, because it's in the config directory too.
- `sync/syncState.ts` also uses `vault.adapter`, for the same reason: it writes into the plugin folder. Page IDs are validated before they become file names.
- `electronRenderers.ts` `drawSvg` reads `outerHTML` to get the finished SVG's markup, and never assigns it. `captureMermaidCharts` queues renders with `.then()`, because the publisher renders pages in parallel but Obsidian's Mermaid has one configuration.
- `sync/obsidianVault.ts` `pathInUse` calls `vault.adapter.exists`, because the Vault API compares paths by case and Windows and macOS file names don't. `create` writes imported notes under a temporary `.tmp` name and renames them, so plugins that run commands on new notes (Templater) never see pulled content as a new note.
- `ConfluenceSettingTab` keeps `display()` as a fallback for Obsidian before 1.13.0 and calls the pre-1.13 `setDynamicTooltip` through a typed cast. When `minAppVersion` reaches 1.13.0, drop both and `renderSections`.
- The bundle contains code the plugin never runs, which the community review reports: `localStorage` (Atlassian's feature-flag client inside the lib). Electron IPC (`@electron/remote`) is real and needed for rendering. The README's Disclosures section covers both. Check after every lib upgrade that `main.js` still has no `require("node:fs")`.

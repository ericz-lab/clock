# Clock - agent guide

Read this before touching code. Users read [README.md](README.md). This repository is an ai-space app; the contract is ai-space `docs/app-spec.md` (spec 1) and `space.yaml` is the only file ai-space reads.

## Rules

1. **The viewer's time.** The instant is the device's clock; a city's wall time comes from its IANA zone through `Intl` in `web/zones.js`. Faces read only `getHours/getMinutes/getSeconds/getMilliseconds` of the `ZonedTime` they are given and format dates through `ctx.date`, never `new Date()` fields, or a city would show local time. The server keeps no state and sends no time.
2. **Faces are self-sizing.** A face draws into a size container and uses `cq` units only, so the same code draws the full screen and the gallery thumbnails. Never size a face with `vw`/`vh` or fixed pixels.
3. **Loopback only, allowlist only.** The service binds `127.0.0.1:${PORT}` and serves only the files in `src/app.ts` `STATIC`; add a new web file there (and to `src/app.test.ts`).
4. **Pages keep the three page rules** (ai-space `docs/app-spec.md#app-pages`): full-bleed; every string from the `zh`/`en` dictionary in `web/app.js` with the 中 / EN switch, following `?lang=`, then the saved choice, then the browser; a theme button cycling system → light → dark, applied in `<head>` before the first paint. Every face has a light and a dark token set in `web/app.css` (the dark set is written twice: system dark and `[data-theme="dark"]`). Check at 1440 px and 375 px, both languages, both themes.
5. **Pages load the space's scripts**: `/_space/usage.js` and `/_space/feedback.js` in `<head>` (checked by `src/app.test.ts`).
6. **No build step, no runtime dependency.** `web/` is plain ES modules served as is.

## Stack and runtime model

- Bun + TypeScript service: `src/index.ts` boots `Bun.serve` (idle timeout 30 s), `src/app.ts` routes.
- `web/index.html` page shell; `web/app.js` settings (localStorage `clock.*`, overridable by `?face=&h24=&seconds=&theme=&lang=`), toolbar, gallery, frame loop, screen wake lock; `web/faces.js` the ten faces, each `{ id, name, mount(root, ctx) -> { update(now) } }`; `web/words.js` word-clock grids and lighting rule (pure, tested); `web/zones.js` city catalog, zone offsets (looked up once a minute per zone), `ZonedTime`, relation to local time, city search (pure, tested); the world view (tiles, picker, city tag) lives in `web/app.js`, cities in localStorage `clock.cities` (ids: `local`, a catalog id, or an IANA zone); `web/app.css` tokens, chrome and one block per face.

## Directory map

```
space.yaml           * manifest: identity, service, deploy checks (git deployment, spec 1)
space.release.yaml   * the app store package (spec 2): version, launch, build
.github/workflows/     release.yml: tag v<version> -> signed .spaceapp on the GitHub release
scripts/pack.ts        local `bun run pack`
src/index.ts           boot, SIGTERM
src/app.ts           * routes (allowlist)
src/*.test.ts          routes; word clock grids and phrases; zones
web/faces.js         * the faces; to add one, append to FACES and add its CSS block and light/dark tokens
web/words.js           word clock grids (EN 12x9, ZH 6x5)
web/zones.js           world clock: cities, zone offsets, ZonedTime
web/app.js / app.css   page logic and styles
deploy/post-receive    bare-repository hook on the host
icon.svg               panel icon and favicon
```

## Conventions

- Code, comments, docs and commits in English; UI strings in the dictionary. Commits follow Conventional Commits.

## The system bar

Inside ai-space the page's own header folds away and the panel's one bar stands over the app.
Every control in the header that the person needs carries `data-space-item` (`="main"` for the main
action, `="back"` for the way out of what is open), or it cannot be reached there; full screen stays in the page (a browser grants it only to a press there), the language and theme buttons are not marked. Keep the
`bar.js` line in the page's `<head>` and the `space-bar` listener in `web/app.js`
(docs/app-spec.md#the-system-bar in ai-space).

## Commands

```bash
bun install
PORT=9190 bun src/index.ts
bun run check                    # typecheck + tests
```

## Environment variables

Provided by ai-space: `PORT`. Nothing else is read.

## Deployment

- Runs on the space host as an ai-space supervised service (`space-clock.service`, user level), port 9190; `space app service clock`, `space app restart clock`, logs `journalctl --user -u space-clock -f`.
- Deploy: `git push deploy main` to the bare repository `<workspace>/repos/clock.git` on that host; its `post-receive` hook (`deploy/post-receive`) runs `space app deploy clock`: checkout, `bun install --frozen-lockfile`, `deploy.check`, restart, wait for `/healthz`; a failure keeps the previous tree and service.
- A new app's first deploy also needs `space app sync` on that host, which registers the directory.
- Public URL: the space router's wildcard hostname `clock.<SPACE_DOMAIN>` (manifest `url: /?lang={lang}`), behind the space's access layer.
- Source: GitHub `ericz-lab/clock` (public, MIT, remote `origin`). After a deploy, `git push origin main`.
- App store: `space.release.yaml` (spec 2) is the package; it must carry `space.yaml`'s components minus `service`/`url`/`deploy` (`src/release.test.ts`). To release: raise `version` there and in `package.json`, commit, tag `v<version>`, push the tag; `.github/workflows/release.yml` builds `dist/` (`bun run build`), packs `dist`, `web` and `icon.svg`, signs with the `SPACE_SIGN_KEY` secret and attaches the `.spaceapp` files to the GitHub release. Then the catalog (`ericz-lab/ai-space-apps`) lists the new version. `bun run pack` (with `SPACE_CLI` pointing at an ai-space that has `app release`) builds the same packages locally.
- The bundle serves files relative to `import.meta.dir/..`, so `dist/index.js` finds `web/` and `icon.svg` beside it; never use `new URL(..., import.meta.url).pathname` (breaks on Windows).
- Keep `bun.lock` at `"lockfileVersion": 1` while a host runs Bun 1.3.

## Known pitfalls

- The flip face swaps the lower half's text on the lower leaf's `animationend`; reduced motion shortens the animation instead of removing it, or the lower half would never update.

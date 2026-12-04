# Fork maintenance notes

Recorded maintenance baseline: 2026-12-04. This is a snapshot, not a promise that upstream or advisory data is still current.

- Upstream: [https://github.com/DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)
- Integrated upstream commit: [`f89e9c60a9c092281767e7c0db05baec7ac3927c`](https://github.com/DayuanJiang/next-ai-draw-io/commit/f89e9c60a9c092281767e7c0db05baec7ac3927c)
- Previous integrated upstream commit: `2788253c65a2df0796cdb6954785b96c12b2fa00` (maintenance code commit `aff8eeb5f9abd71a50d9432a19fb61031561f7f6`)
- Deployment branch: `main`

This fork retains deployment-specific privacy/indexing settings and function limits while incorporating upstream UI, editor, MCP, and desktop work.

## Preserve these fork differences

| Paths | Intent |
| --- | --- |
| `app/[lang]/layout.tsx, app/robots.ts, app/sitemap.ts, lib/seo.ts` | Keep the configured deployment canonical host, noindex metadata, crawler-readable policy, and empty sitemap together. Robots rules are not access control. |
| `vercel.json` | Keep the noindex header instead of upstream's host redirect. Per-route memory/duration follows upstream (`app/api/**/route.ts` is 30 s since this sync, previously 10 s). |
| `.github/workflows/docker-build.yml` | Keep the fork-specific image publication behavior; the AWS/ECR/ECS/IndexNow steps only run in the upstream repository. Do not publish using upstream ownership/credentials. |
| `package.json` | Keep the React and `@next/third-parties` floors and the scoped overrides below. |
| `package-lock.json; packages/mcp-server/package-lock.json` | Treat the web/desktop/tooling root and MCP server as two independent npm lock scopes. Electron is in the root lock; there is no separate desktop lock. |

See the upstream [offline deployment guide](docs/en/offline-deployment.md) for general options. This fork document takes precedence for its preserved deployment delta.

In this fork the Docker, Electron release and MCP publish workflows are disabled in GitHub settings. Upstream's `publish-dsh.yml` (npm publish of the DSH plugin on pushes to `main` that touch `packages/dsh-plugin/**`) is new and has no repository guard; disable it in the fork's Actions settings as well.

## Dependency and runtime baseline

Use npm and the committed lockfiles. The recorded application uses Next 16.4.5, React 19.3.1 and Electron 45.2.3; root and MCP installs must be checked separately. The web CI uses Node 24; the upstream MCP CI job has its own Node setting and is not evidence that every job pins the same runtime.

Upstream now declares Undici `^7.30.1` directly. The root lock resolves Zod 4.6.7, fast-uri 3.1.9, tar 7.5.24, gaxios 7.3.1 (no longer pulls rimraf/glob 10), google-auth-library 10.9.1 and `@opennextjs/cloudflare` 1.20.19. The MCP lock resolves Hono 4.13.23. Transitive refreshes in this sync only used releases at least 7 days old. The existing OpenRouter AI SDK override is a compatibility policy, not a security fix.

The manifest and committed lockfile are authoritative for exact dependency resolution. Review both direct and transitive changes; avoid mixing package managers.

## Resolution policy and removal conditions

| Scoped selection | Current declaration | Reason |
| --- | --- | --- |
| `@openrouter/ai-sdk-provider > ai` | `^6.0.1` | Retain the existing AI SDK compatibility selection (also present upstream). |
| `@tailwindcss/typography > postcss-selector-parser` | `^7.1.6` | Active: typography 0.5.20 still pins 6.0.10 (GHSA-rj75-hqrm-r3gf). |

Removed in this sync: `@node-minify/core > glob` (`@node-minify/core` 10.5.0 no longer depends on glob, and `^10.5.0` is itself inside the GHSA-3g3m-2fjr-6pw4 range) and `miniflare@5.20261006.1-alpha > undici` (that Miniflare version is no longer in the graph; the current Miniflare pins Undici 7.30.1 itself). Removing them did not change any resolved version.

For every entry above, remove or narrow it only after the parent dependency naturally resolves a patched compatible version, a fresh lockfile proves the vulnerable path is absent, the affected tests pass, and the relevant application/docs/MCP build passes. Change one dependency family at a time. Preserve parent-specific major-version constraints. Do not use audit suppression or a fabricated package version as a substitute for a fix.

## Known limitations at this baseline

The root npm audit reports 15 findings, all in development, desktop-packaging or Cloudflare tooling that the Vercel web build does not run:

- `cross-spawn` 7.0.6 (Windows-only GHSA-ghv9-86vm-4v8m, via `@electron/rebuild`; also a runtime dependency of the MCP SDK in the MCP lock). 7.1.0 was published on 2026-11-28; refresh after it is a week old.
- `ws` 8.21.0 pinned by Miniflare (wrangler 4.158.0) and used by jsdom (GHSA-37g9-w4hg-h9qr). The fixed Miniflare ships with wrangler 4.171.0, published on 2026-12-03.
- `terser` 5.46.0 pinned by `@node-minify/terser` 10.5.0 under `@opennextjs/aws` (GHSA-6jpm-p5cq-9q44); the fix needs `@node-minify/terser` 11, a major the parent does not accept.
- electron-builder 26.18 chain: `minimatch` 9/10 and `tar` 7.x advisories are fixed only in new majors (minimatch 11, tar 8).

The MCP lock reports only the `cross-spawn` finding. Web CI, MCP unit tests, MCP build and package check, and the web build were verified locally; the MCP packed-package browser tests, Electron GUI, installers and signing were not exercised in this sync.

## Future upstream sync and release

1. Compare upstream changes against the preserved paths above and keep unrelated local work intact.
2. Use the repository package manager and lockfile; review scoped overrides and affected regression tests.
3. Keep source checks, CI, provider build readiness, live-page checks, and external-service behavior as separate evidence.
4. Inspect added files and diffs for credentials before publishing. Store real credentials, deployment addresses for private services, user data and environment values outside Git.
5. After the reviewed commit is deployed, verify the intended domain and indexing policy. Remove only task-created branches that are already merged; preserve unrelated and unmerged branches.

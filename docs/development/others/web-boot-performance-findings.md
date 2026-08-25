# Web boot performance findings (makefaster session, 2026-08-25)

A measurement-driven performance loop (makefaster.dev methodology) was run against the
production web build (`vite build` SPA + `next build`, served by `next start`), measuring the
authenticated home page with Lighthouse 13 (desktop preset, simulated throttling, median of 3
runs, cold + warm). **No change cleared the keep threshold (≥5% cold-LCP improvement), so no
optimization was kept** — but the profiling surfaced several structural findings that are worth
recording for future performance work.

## Baseline (median of 3, Lighthouse desktop preset)

| mode | LCP    | TTI    | FCP    | TBT   | transfer |
| ---- | ------ | ------ | ------ | ----- | -------- |
| cold | 9.53 s | 9.54 s | 0.94 s | 496ms | 8.7 MB   |
| warm | 3.18 s | 3.22 s | 0.65 s | 412ms | 0.6 MB   |

The LCP element is the home greeting portrait (`HomePortrait`). Simulated cold LCP is almost
entirely bandwidth-bound: \~7.9 MB of the 8.7 MB total transfer is in flight before the LCP
paint.

## Findings

### 1. The `@lobehub/ui` barrel drags heavy lazy-only code into the eager boot graph

`index.html` modulepreloads **82 scripts, 12.3 MB raw (\~3.5 MB compressed)**. The dominant chunk
(4.7 MB raw / 1.16 MB gzip) contains `elkjs` (1.4 MB), `hast-util-from-html` + `parse5` (\~1 MB),
`katex`, `beautiful-mermaid`, `@pierre/diffs`, and most of `@lobehub/ui` — none of which the
home shell needs synchronously.

Root cause: eager modules (e.g. `src/utils/router.tsx`) import light components
(`ConfigProvider`, `ThemeProvider`) from the `@lobehub/ui` **barrel**, and the bundler retains
the barrel's full import set once any consumer imports it — one lazy usage of `Markdown` or
`Mermaid` anywhere promotes the whole markdown/mermaid pipeline into the entry's static graph.
An experiment that bypassed the barrel with per-member proxy modules (mirroring the existing
`lobeIconImports` plugin) cut the eager modulepreload set to 6.6 MB raw, **but total pre-LCP
transfer barely moved** because the home surface itself (composer editor, markdown suggestions,
model icon catalogs) statically renders most of that code and the route preloader fetches the
rest — so simulated LCP did not improve and warm LCP regressed from deeper lazy waterfalls.
The barrel bypass is only worth revisiting **together with** making the home surface mount less
chat machinery eagerly.

### 2. The 402 KB `aiProvider.getAiProviderRuntimeState` response is fetched twice at boot

Two byte-identical queries (\~800 KB total compressed transfer, plus double JSON parse and double
server work) fire 2 ms apart during boot. They come from **separate SWR caches**, so neither
SWR's dedupe window nor `dedupingInterval` on the hook collapses them — they end up batched
into one TRPC HTTP request containing the same procedure twice. `config.getGlobalConfig` (×3)
and `user.getUserState` (×3) show the same pattern. Fixing this requires finding why two SWR
cache providers both run the boot fetch, not tuning dedupe intervals.

### 3. Background preloading competes with the boot critical path

`startPostRenderInitialization` starts builtin-tool-surface registration, connector fetches, and
idle route preloading right after first paint; with the `agent`/`agents` tasks at
`idleDelay: 1500` this puts **\~1.5 MB of prefetched scripts on the wire before the LCP paint**,
competing with the data fetches the greeting actually waits on. Anchoring the preloads to
`window` `load` + a settle window measured −104 ms cold LCP (−1.1%) — real but below the 5%
keep bar on its own.

### 4. Not the bottleneck (measured, so recorded)

- **Preloading the LCP portrait image** from the server-rendered shell: no effect. The image
  loads in \~110 ms; LCP is gated by the JS/data render chain, not image discovery.
- **`/_spa/*` assets have no immutable cache headers** in the self-hosted path (`next.config`
  headers cover `/app-icons`, `/videos`, etc., but not `/_spa`). Warm runs revalidate every
  hashed asset. This did not dominate warm LCP in measurement (warm is data-fetch-bound), but
  it is a cheap correctness win for self-hosted deployments fronted by a CDN.

## Reproduction

Lighthouse 13, `--preset=desktop`, headless Chrome, authenticated via a seeded session cookie in
the browser cookie jar (Lighthouse's storage reset preserves cookies), cold = fresh profile,
warm = persistent profile with `--disable-storage-reset` after one priming visit, median of 3.

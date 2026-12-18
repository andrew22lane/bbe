# Changelog

All notable changes to `@andrew22lane/bbe`. Tags are the source of truth; this file explains
what changed and why, in plain terms, for a consumer deciding whether to bump.

## Unreleased: a LICENSE file

The repo is public so sites can install it by git tag, but it carried no license and
`package.json` said `UNLICENSED`. A `LICENSE` file now says who may use it: Design Hacker Inc.
and its clients, inside work Design Hacker built for them, as their signed agreement allows.
`package.json` points at it (`SEE LICENSE IN LICENSE`). No code changed, so nothing to bump.

## v1.8.1: selector lists inside :where() and :is(), and kit-pack parity from kit.url

Two defects found on 2026-09-30, one in the kit check and one in the v1.8.0 kit-pack WARN.

**The kit check read `:where(h1,h2,h3,p)` as bare `h2` and `h3`.** `tools/kit-drift.mjs`
split a selector list on every comma, parentheses or not. So `.bh :where(h1,h2,h3,p){}` was
cut into `.bh :where(h1`, `h2`, `h3` and `p)`, and `h2` and `h3` matched the reserved bare
selectors. dh-dashboard hit it tonight, and worked around it by splitting the rule into four
separate `:where()` rules. That workaround is no longer needed.

- **Fixed: the splitter cuts only on top-level commas** (depth 0, outside parentheses and
  brackets), then judges each selector as before. `.bh :where(h1,h2,h3,p)` and
  `.dash :is(h1,h2)` are scoped under a class, so they pass. `h2, .x` still fails on `h2`.
- **One rule you should know:** a top-level `:is()` or `:where()` with nothing in front of
  it counts as bare, because it styles the element everywhere. `:is(body,.y){}` is a bare
  `body` and fails. `:not()` is never unwrapped.

**The kit-pack WARN printed on 8 of 23 consumers.** v1.8.0 only ran it when `kit.local` was
set. 20 of 23 consumers link the CDN kit by `kit.url` and have no local kit file, so they
were skipped, and the WARN showed on 8 PRs tonight instead of the full estate.

- **Fixed: with no `kit.local` and a `kit.url`, the gate fetches the kit** (Node fetch, 10
  second timeout, redirects followed) and runs the same comparison on the fetched CSS.
  `kitPack.kitSource` says where the CSS came from: `"local"`, `"url"`, or
  `"skipped: no kit"`. If `kit.local` is set it still wins and nothing is fetched.
- **A failed fetch is a WARN, never a failure.** The gate prints `KIT-PACK: could not fetch
  kit.url (<reason>)`, the exit code does not change, and nothing crashes.
- **New: `BBE_KIT_PACK_OFFLINE=1` skips the fetch** for air-gapped CI. `--json` then reports
  `kitPack: { skipped: 'BBE_KIT_PACK_OFFLINE=1', kitSource: 'skipped: offline' }`.
- `--json` `kitPack` always carries `kitSource` now, and a failed fetch adds `fetchError`.
  `scanKitPackAuto(repoRoot, config)` is the new async entry point. `scanKitPack` stays sync
  and local only.
- Tests: `test/kit-check.mjs` cases 18 to 22, `test/kit-pack.mjs` (a tiny local `node:http`
  server, so no network is needed).

**Who gets it:** nobody, until they bump. Expect the KIT-PACK line to start showing on the
consumers that only had `kit.url`.

## v1.8.0: one exclude list, and the kit is checked against the pack

For 19 days the nightly estate job in dh-hub showed 7 of 18 surfaces in RATCHET BREACH
that were fine. CI read 0 brand hits on those trees and the nightly read 154. Same code,
same trees. The cause was TQ-101's failure class: two exclude lists reaching one scanner.
`bbe-gate` built its list inline (defaults, `tools`, `exclude`, the kit file, `buildDir`).
The nightly imported `scanRepo` and `DEFAULT_EXCLUDE` and built `[...DEFAULT_EXCLUDE,
...config.exclude]` itself, so it missed `tools`, the kit file and `buildDir`.

- **New: `tools/gate-exclude.mjs`, `effectiveExclude({ repoRoot, config })`.** It returns
  exactly the list `bbe-gate` used to build, in the same order. `bbe-gate` now calls it,
  and the nightly imports it, so CI and the nightly cannot disagree. Gate behaviour is
  unchanged: same `--json` and same text output on a repo with `exclude`, `kit.local` and
  `buildDir`, and the selftest and every existing test give the same results.
  `EXTRA_EXCLUDE` moved into it.
- **New: the kit-pack check, `tools/kit-pack.mjs`, WARN tier.** When `kit.local` names a
  kit file, the gate lists the kit colours that are not in `brand/<pack>.brandpack.json`
  and the pack palette colours the kit never uses. The palette is `outputs.web.palette`,
  else `tokens.color`, else every hex in the pack (only 3 of the 9 real packs carry
  `outputs.web.palette`), and the source used is reported as `kitPack.paletteSource`. It prints
  `KIT-PACK: <n> kit colours not in pack: #...` and `KIT-PACK: <n> palette colours not in
  kit: #...`, and `--json` gains `kitPack: { kitNotInPack, paletteNotInKit }`. With no
  `kit.local` it reports `kitPack: { skipped: 'no kit.local' }`. It never changes the exit
  code: a gate that goes red on routine work gets switched off. Colours are compared as
  lowercase 6-digit hex, alpha dropped.
- Measured before release: the heathers-heroes kit has 20 colours not in its pack, and
  franchise-watchlist has 0 both ways.
- Tests: `test/gate-exclude.mjs`, `test/kit-pack.mjs`.
- Also in this tag: engine/lib.mjs reveal script batches getBoundingClientRect reads before classList writes (PR 3, merged 2026-09-22, unreleased until now). Every engine-built page's inline reveal script changes by that one line; behaviour is meant to be identical.

**Who gets it:** nobody, until they bump. The nightly in dh-hub is the first consumer.

## v1.7.0 — every inline script must parse

On 2026-09-18 the VHC site (andrew22lane/vhc-site) was one click from its domain flip
with every lead form dead. A copy edit put an apostrophe ("We'll") inside a
single-quoted JS string on the homepage and /start/. The form script threw a
SyntaxError on load and every gate passed, because none of them read JavaScript as
JavaScript (relay incident 11239). VHC's own gate got a parse check that day. This moves
it into the shared gate, so every brand gets it by bumping one pin.

- **New: the script check, `tools/script-parse.mjs`, always on.** Every inline
  `<script>` with no `src`, on every `.html` page in the source and in `buildDir`, is
  parsed: classic scripts with `new vm.Script` (compile only, browser rules, so a
  top-level `return` fails), `type="module"` with `node --check`, and JSON blocks
  (`application/ld+json`, `application/json`, `importmap`, `speculationrules`) with
  `JSON.parse`. A hit prints `SCRIPT: <file>:<line>` with the page line of the error.
  One hit is exit 1. Output and `--json` report pages read, scripts and JSON blocks
  parsed, and skipped non-code types, so a check that saw nothing can't pass quietly.
- **A named `buildDir` with no built pages is BLIND, exit 2**, same as kit and head.
- **Source templates:** `{{NAME}}` placeholders in a source page are read as `null`,
  so bex-site's `portal-builder/template-v2.html` and `template-v4.html`
  (`const SNAPSHOT = {{SNAPSHOT_JSON}};`) still get the rest of their script checked.
  Built pages are never substituted.
- **Measured before release, 19 consumer repos at their default branch:** zero hits
  on source pages (the only two before the template rule were those bex-site
  templates). VHC was also BUILT: at the broken commit it fails with both pages named at
  the "We'll" line; at `main` it passes, 52 pages, 175 scripts + 85 JSON blocks.
- **Known gap:** six repos read 0 pages because their pages come from a build or a
  worker and they name no `buildDir` (gab-site, embody-app, proveit-domain, dh-capture,
  bbe-ask, bex-forms). They pass this check without it proving anything until they do.
- Tests: `test/script-parse.mjs`, case 1 is the exact VHC line.

**Who gets it:** nobody, until they bump. Every consumer pins a tag. See the Consumers
table in the README for where each one sits.

## v1.6.3 — a page without a `<head>` element is still a page

`<head>` is optional in HTML: a document that opens with `<!doctype html>` and goes
straight to `<meta>` and `<link>` is complete, and the browser inserts the head itself.
The page test required a literal `<head` AND `</head>`, so a worker written that way was
read as "not a page" and skipped by both the kit link check and the head check.

Measured on proveit-domain 2026-09-16, whose `worker.js` renders exactly that shape: the
kit check scanned 5 files, **0 pages**, and passed having proven nothing. Same class of
defect as the v1.5.0 one, a different cause: there, the pages existed only after a build;
here, the pages were in source and did not look like pages.

- **`isPageFile` now counts a `.mjs`/`.js`/`.cjs` file as a page when it carries a
  `<!doctype html>`**, as well as when it carries an explicit head element. Both scanners
  import that one function, so they cannot disagree.
- **The fragment guard is unchanged.** A helper that returns a lone `<link>` with no
  doctype and no head element (pages.mjs's `leafletHead()`, the v1.3.1 case) is still not
  a page. Covered by a test so it stays that way.
- After this, proveit-domain reads 1 page, 0 hits, and passes with no config change. It
  needed no `buildDir`: a worker has no build output, so v1.5.0 alone could not have
  fixed it.
- Tests: `test/kit-check.mjs` cases 15-17.

## v1.6.2: the loop seam is sealed in the right order

`make-loop.sh` put the crossfaded seam LAST and the `<video loop>` then jumped back
to frame 0: a one-second backward skip on every repeat, which read as a glitch on
the demo. Measured 2026-09-16: last frame vs first frame 13 dB PSNR. The seam now
comes FIRST and the clip ends on the frame just before the tail, so the repeat lands
where the seam begins; on the bex Liberty Hill clip the seam now measures 17.8 dB
against an 18.8 dB adjacent-frame baseline, the same as any other frame pair. Output
is (seconds minus the crossfade) long. Posters are taken after the blend, not inside it.

## v1.6.1: the background video resumes when the tab comes back

Found on the demo: a page hidden (tab switch, app pane hidden) pauses the video, and
the IntersectionObserver never refires because the section never left the viewport,
so the hero stayed on a frozen frame. The script now listens for `visibilitychange`
and calls `play()` again when the page is visible and the section is in view.

## v1.6.0: one ambient background video per page, as a block

Andrew ruled 2026-09-16, an exception to the design standard: ONE ambient background
video per page, hero only, slow, low-contrast, behind a scrim, no faces or text in the
clip, poster frame under reduced-motion and on slow connections, never behind a form or
pricing table. Every other section still uses CSS motion or stays still. This makes the
recipe a block so no project hand-rolls it again.

- **`engine/bg-video.mjs`** (new): `bgVideoCSS()`, `bgVideoScript()`, `bgVideo({mp4,
  webm, poster, posterAlt, mobileMp4, mobile, scrim, content, tag, className, attrs})`.
  Two brand-blind custom properties, `--bgv-fade` (default `.6s`) and `--bgv-scrim`
  (default `rgba(0,0,0,.55)`), a kit sets them, the engine ships no color. Sources carry
  `data-src`, never `src`, so nothing downloads until an IntersectionObserver says the
  section is in view; the script bails outright on reduced motion, a saveData/2g/3g
  connection, or a narrow viewport with no `data-mobile="video"` opt-in. No `autoplay`
  attribute ever, the script starts playback itself, the only way that is reliable
  cross-browser with `muted`.
- **`createEngine` gains `bgVideo`, `bgVideoCSS`, `bgVideoScript`.** `page()` appends
  `bgVideoScript()` right after the reveal script (or, on a `shell:'bare'` page, in the
  equivalent slot) ONLY when the body contains `class="bg-video`. A page that does not
  use the block ships the exact bytes it always did, proven by `test/bg-video.mjs` and
  unchanged by `test/smoke.mjs`.
- **`tools/make-loop.sh`** (new) + `bbe loop` subcommand: trims, scales to 16:9, strips
  audio, seals the loop seam with a 1s crossfade, optionally tints toward a brand color,
  and writes the five files a `bgVideo()` call needs (`.mp4`, `.webm`, `-mobile.mp4`,
  `-poster.webp`, `-poster.jpg`) plus a size table. Accepts `lavfi:<spec>` so a loop can
  be synthesized with no stock footage and no download.
- **`bbe-gate` gains a `bg-video` check**, `tools/bg-video-check.mjs`, wired in next to
  the kit and head checks. It reads ONLY `bbe.config.json`'s `buildDir`, there is no
  source fallback, because the markup only exists after a build runs, and unlike kit/head
  a site that never uses the block, or has not built yet, is SKIPPED, never blind-failed:
  reading zero pages is normal here, not a partial rollout. It fails a built page that
  stacks more than one `.bg-video`, a `<video>` missing `muted`, `playsinline`, or
  `poster=`, or a `.bg-video` with no `bg-video__scrim`.
- **Docs**: `docs/BG-VIDEO.md`. A brand pack's `expression.motion.moves` array may now
  include `"bgVideo"` to mark adoption; the gate, not the pack, is what enforces it.
- Three synthesized sample loops (dh-ink, dh-fog, bex-warm) built with `make-loop.sh`
  from `lavfi:` sources, no stock footage, no download, sizes in the build's own report.

## v1.5.0 — the gate reads the pages a build writes

Found while verifying the v1.4.0 head check, the day after it shipped: on a site from
`bbe new-surface --kind site`, built with `npm run build`, `bbe-gate` printed
`head check ... (0 files checked)` and PASS. An engine site's pages only exist in
`dist/` (build.mjs calls `engine/lib.mjs head()`), and the gate only ever read source.
The kit check's link-first half had the same scope. A gate that checks 0 files and
passes is not a check.

- **`buildDir`: the kit and head checks now read built pages.** New optional
  top-level key `"buildDir": "dist"`. When set, the head check reads every `.html` page
  there, the kit check runs its link-first half there (the reserved-token half stays on
  source), the directory is kept out of the source walks and the hex ratchet so nothing
  counts twice, and a missing directory exits 2 with "build first". The reusable workflow
  runs `npm run build` before the gate when `buildDir` is set (new `build-command`
  input). `bbe new-surface --kind site` writes `"buildDir": "dist"`. **A check that reads zero
  pages now exits 2**, head and kit alike: it prints `KIT BLIND` / `read ZERO pages` and
  fails. Measured across every consumer on `main` the day this landed, one repo is
  affected by the kit half (`proveit-domain`, an engine site with no source page), and
  its fix is one `buildDir` line.

- Tests: `test/kit-check.mjs` cases 12-14 and `test/head-check.mjs` cases h-j cover the
  scanners; `builtOutputChecks()` in `test/smoke.mjs` adds 10 end-to-end checks against
  the real scaffolded site, including a stripped favicon in `dist/index.html` failing the
  gate, a missing `dist/` exiting 2, and `--json` reporting `blind: true`.
- `engine/lib.mjs` is untouched, byte-identical since v1.0.1.

## v1.4.0 — the head check (one favicon, one default share image)

Andrew, 2026-09-15: "same favicon should be used for all pages created, and a default
branded share image must be auto set up for all pages made." The kit check
(v1.3.0) proved every surface links ONE stylesheet and defines none of its own reserved
tokens. It said nothing about the two tags every page ships in its `<head>` by hand: the
favicon, and the `og:image`/`twitter:card` pair a link unfurls with when it is pasted
anywhere. This closes that gap the same way — a gate check plus a scaffold that wires it
in on day one, rather than a rule that has to be remembered per page.

- **`bbe.config.json`'s `kit` object gains two more optional keys**: `"favicon"` and
  `"ogImage"`, both absolute URLs. Each is independently opt-in, exactly like `kit`
  itself — a repo with neither key set behaves exactly as it did on v1.3.1, and a brand
  can wire in one before the other. There is no migration: nothing breaks for a consumer
  that does not touch this.
- **`bbe-gate` gains a head check**, `tools/head-check.mjs`, run right after the kit
  check with the same no-ratchet posture: one hit fails the build, every time. When
  `kit.favicon` is set, every page the kit check already treats as a page (any `.html`
  file, or a `.mjs`/`.js`/`.cjs` file that assembles a whole page) must carry a
  `<link rel="icon" ...>` whose href resolves to EXACTLY `kit.favicon` — missing it, or
  pointing somewhere else, is one hit. When `kit.ogImage` is set, every page must carry a
  `<meta property="og:image" content="...">` with ANY non-empty value — a page-specific
  share image (a blog post's own card) is allowed to override the brand default, so the
  VALUE is never compared to `kit.ogImage`, only its presence — plus a
  `<meta name="twitter:card" content="...">` alongside it, because Twitter/X ignores
  `og:image` without one. Prints as `head check   favicon <url> · og:image (N files
  checked)`, and each hit as `HEAD: <file>:<line> <reason>`. Two keys absent (or no
  `kit` object at all) prints a one-line skip warning, same style as the kit check's,
  never a FAIL.
- **Href/content resolution reuses kit-drift.mjs's own escaping logic**, exported for
  this: `isPageFile` (what counts as a page, so the two scanners can never disagree),
  `resolveTemplateVar` (a bare `${identifier}` href resolved via that identifier's own
  same-file string assignment) and `lineAt`. A worker-rendered page whose favicon href is
  a template variable — the exact shape `bbe new-surface` itself now scaffolds — is
  detected the same way v1.3.1 already detects a template-variable kit link.
- **`bbe new-surface` wires it in on day one.** The pack's `outputs.web.kit.favicon` /
  `.ogImage` (or `--favicon <url>` / `--og-image <url>`, the escape hatch for a pack not
  yet updated) get written into the scaffolded `bbe.config.json`'s `kit` object AND into
  every generated page head: a site build's `extraHead` slot (so the shared,
  byte-frozen `engine/lib.mjs` stays untouched) and a worker's inline `<head>` template.
  Tags emitted: `<link rel="icon" type="image/svg+xml" href="{favicon}">`,
  `<meta property="og:image" content="{ogImage}">` with `og:image:width`/`:height` set
  to `1200`/`630`, `<meta name="twitter:card" content="summary_large_image">`, and
  `<meta name="twitter:image" content="{ogImage}">`. Neither flag present, neither key
  on the pack: the scaffold writes exactly what v1.3.1 wrote, nothing new to fail the
  head check because there is nothing to check.
- Tests: `test/head-check.mjs` (new, 14 cases a-g, the same throwaway-fixture-repo style
  as `test/kit-check.mjs`) and a `headEndToEndCheck()` block in `test/smoke.mjs` proving
  `bin/bbe-gate` wires `scanHead` in correctly — reads `kit.favicon`/`kit.ogImage`,
  prints the report lines, fails the build on a real hit. `npm test` now runs
  `test/kit-check.mjs`, `test/head-check.mjs` and `test/smoke.mjs`, all green.

## v1.3.1 — kit link detection through escaped hrefs and template variables

Reported by two bex-site workers wiring wave-2 surfaces onto the ONE kit on 2026-09-13: the
v1.3.0 link-first check read `<link rel="stylesheet" href="...">` from HTML and from CSS/JS
strings, but missed three real shapes, so `next-step.mjs`, `leads-worker/src/render.js` and
`pages.mjs` all read as a KIT hit ("missing kit link") while they actually link the kit first.

- **Escaped quotes.** A plain JS string built with concatenation carries `\"` where an HTML
  file or a backtick template literal carries a bare `"`. `next-step.mjs`'s real head is one
  such string; the old regex required `rel=` to be followed immediately by a bare quote
  character, so it silently matched nothing in the whole file. The link and href regexes now
  tolerate one optional literal backslash in front of either quote character.
- **A `${var}` href resolved via its own same-file string assignment.** A page that self-hosts
  the kit (leads-worker: CSP is `default-src 'self'`, so the CDN URL never appears in the file)
  writes `href="${KIT_PATH}"` where `export const KIT_PATH = '/_kit/bex-kit-v1.css'` sits
  elsewhere in the same file, single-quoted. A bare `${identifier}` href is now resolved by
  finding that identifier's own string assignment (single- or double-quoted) in the same file
  and comparing its BASENAME against `kit.url`'s and `kit.local`'s. A variable built from OTHER
  variables (not one plain string) is not resolved — it still falls through to the existing
  embedded-URL-string check, unchanged.
- **A `.mjs`/`.js` file is only a page when it assembles one.** The old rule treated any
  `.mjs`/`.js` file containing a `<link rel="stylesheet">` substring ANYWHERE as a page needing
  its own kit-first link. `pages.mjs`'s `leafletHead()` helper returns exactly one such link —
  Leaflet's own vendor CSS, a fragment with no head of its own, the real page head being
  assembled elsewhere — and was read as "the page" that missed the kit. A `.mjs`/`.js`/`.cjs`
  file now counts as a page only when it carries BOTH `<head` and `</head>`; a `.html` file is
  still always a page.
- **What still cannot be seen, on purpose:** a template variable assembled from OTHER
  variables (e.g. `` `${BASE}${KIT_LOCAL_HREF}?v=${BUILD}` ``) is not resolved into a single
  string, so it still relies on the kit URL or local path appearing literally elsewhere in the
  file. That is an existing, separate blind spot (unrelated files already pass through it by
  accident) and is out of scope for this fix.
- Tests: five new fixture cases in `test/kit-check.mjs` (escaped double quotes; a single-quoted
  variable feeding a template-literal href; a `${KIT}` variable resolved by same-file basename
  match; the kit linked but not FIRST, still a hit; no kit reference at all, still a hit).
  `npm test` runs `test/kit-check.mjs` (now 15 cases) and `test/smoke.mjs`, both green.

## v1.3.0 — the kit-aware gate

Enforces `vault/core/ONE-SYSTEM-LAW.md`: every brand runs on exactly ONE kit file, linked
first by every surface, and no surface defines its own color tokens, fonts, buttons or nav.
Written after eight bex surfaces each hand-typed their own button and passed the old gate,
with two primary teals live on the estate at once — the hex ratchet proved "no raw hex
outside the pack" and said nothing about whether two surfaces looked alike.

- **`bbe.config.json` gains an optional `kit` object**: `{ "url": "...", "local": "...",
  "reserved": [...] }`. `url` is the CDN kit URL every consumer links. `local` is for the
  one repo per brand that BUILDS the kit file — its own pages link it by a local/relative
  path instead of the CDN URL, and `local` is accepted as an equivalent link target.
- **The kit file itself (`kit.local`) is EXEMPT from the hex ratchet automatically.** A
  consumer no longer adds `"kit"` (or the kit's own path) to `exclude` by hand to get the
  same effect — `bbe-gate` does it from `kit.local` the moment the field is set. Every one
  of the seven 2026-09-13 kit mints needed the manual exclude before this fix; none will
  need it going forward.
- **Every built page must link the kit FIRST.** Any `.html` file, or `.mjs`/`.js`/`.css`
  file that renders one, is read for its stylesheet references in document order; the kit
  (`url` or `local`) must be the first `<link rel="stylesheet">` or `@import`. A page with
  no kit reference at all is also a miss.
- **No reserved token outside the kit.** A `:root` block, `@font-face`, or a bare `.btn`,
  `.btn-primary`, `.btn-ghost`, `.nav`, `body`, or `h1`–`h4` rule declared anywhere but the
  kit file itself is a KIT hit. Override the list with `kit.reserved`.
- **No ratchet on KIT hits.** Unlike the hex baseline, which only fails on a RISE, one KIT
  hit fails the build, every time. `KIT hits: N` prints on its own line, human and `--json`.
- **No `kit` object in the config at all: skipped, with a one-line warning**, so a brand
  that has no kit yet keeps passing instead of going dark. `--json` carries the same fact
  as `kit.checked: false`.
- Fixed a field-name bug in the branch this shipped from: the scanner and the gate's own
  validation read `kitLocal`, but every kit mint on 2026-09-13 wrote the field as `local` —
  the exemption and the local-link recognition would have silently never matched a single
  one of them. Renamed throughout to `local` before this ever reached a consumer.
- Tests: `test/kit-check.mjs` (unit, six cases against `tools/kit-drift.mjs` directly) and
  a new end-to-end block in `test/smoke.mjs` proving `bin/bbe-gate` wires the config field,
  the automatic exemption, and the skip warning together. `npm test` runs both.

## v1.2.0 — one config file, one installed scanner

`bbe.config.json` replaces `tools/brand-gate-baseline.json` (still honoured when absent, so
an unmigrated repo keeps gating). `exclude` is additive to the scanner's own defaults, the
same contract `estate.json` already used. See `docs/MIGRATE-GATE.md`.

## v1.1.0 / v1.0.1 / v1.0.0

The package's first shape: `engine/lib.mjs` installed instead of byte-copied, `bbe
new-surface` scaffolding a clean repo, the brand-drift hex gate, and the reusable
`bbe-gate.yml` workflow every consumer calls instead of vendoring.

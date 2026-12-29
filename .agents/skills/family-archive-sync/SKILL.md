---
name: family-archive-sync
description: Keeps the two sibling family tree archives (jamieasp/aspinall-family and jamieasp/thomas-family) visually, functionally, and structurally in sync while keeping all family data strictly private to each repository. Use whenever editing UI, styling, layout, icons, PWA config, or interactive features in either family archive, or when auditing parity between the two repos.
---

# Family Archive Sync

`jamieasp/aspinall-family` and `jamieasp/thomas-family` are sibling static Progressive Web Apps maintained in separate GitHub repositories so each half of the family only sees its own data.

Expected local paths when both repos are available:
- `/home/antigravity/jamieasp/aspinall-family`
- `/home/antigravity/jamieasp/thomas-family`

If the sibling repo is not mounted yet in an older conversation, clone it locally first:
```bash
git clone https://github.com/jamieasp/<sibling-repo>.git /home/antigravity/jamieasp/<sibling-repo>
```

## Hard Boundary: Data Never Crosses Repos

Never copy, reference, or leak family-specific content from one repository into the other:
- `PEOPLE`, `PLACES`, `MIGRATIONS`, `DOC_SCANS`, `PLACE_PHOTOS`, `ORAL_STORIES`, `GEN_TITLES`, `SEG_NAMES`
- `images/`, `audio/`, `*_ancestral_places.kml`
- Family names, dates, branch IDs, Google My Maps links, and repository descriptions

## What Must Stay in Sync

Whenever you modify any of the following in one repo, port the equivalent change to the sibling repo in the same task (unless the user explicitly asks for a one-repo-only change):

1. **Branding & PWA Shell**
   - Shared inline SVG tree favicon in `<head>`
   - Shared PNG icons in `icons/` (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`)
   - `manifest.webmanifest` structure (relative `./` scope & `start_url`, `display: "standalone"`, `background_color: "#f6f8fc"`, `theme_color: "#188038"`; only `name`, `short_name`, and `description` differ)
   - `sw.js` caching strategy (network-first navigation, stale-while-revalidate same-origin & CDN assets; keep `CACHE_NAME` repo-specific and bump version whenever shell assets change)
   - `<head>` PWA meta tags (`manifest`, `apple-touch-icon`, light/dark `theme-color`, `mobile-web-app-capable`, `apple-mobile-web-app-*`) and HTTPS/localhost-guarded SW registration

2. **Design System & Layout**
   - Material Design 3 CSS variables (`:root` light and `@media (prefers-color-scheme: dark)` tokens, typography, elevation classes, `.prose-story`, `.tree-workspace`, `.tree-fs`)
   - Sticky top app bar, 4-tab navigation (`People`, `Tree`, `Places`, `Stories`), and responsive mobile/desktop breakpoints

3. **Shared Interactive Features**
   - **People tab**: generation sections, branch filter pills, `avatarHTML`, `personRowHTML`, `personHasImagery` + `imageryIcon`, certainty dot/badges, parent-age pills
   - **Tree tab**: pedigree tree, fan chart, pan/zoom/fullscreen, lineage highlight, focus pill, SVG export
   - **Places tab**: interactive Leaflet map + SVG fallback, branch filters, migration lines, place cards, KML export
   - **Person detail modal**: lineage bar, Up/Down navigation, `Story` / `Family` / `Certainty` / `Records` tabs, document/photo lightbox, keyboard/history handling

## Known Intentional Differences (Do Not Overwrite)

- **Audio oral history**: `aspinall-family` has `ORAL_STORIES` audio clips and player controls (`audio/`, `toggleClip`, `seekClip`). `thomas-family` does not currently have audio clips.
- **Imagery schemas**: `aspinall-family` uses both `DOC_SCANS` and `PLACE_PHOTOS`; `thomas-family` uses `DOC_SCANS` (covering certificates, portraits, headstones, engravings, and places). Keep `personHasImagery(p)` aligned with each repo's active imagery fields.
- **CSS delivery**: `thomas-family` currently inlines precompiled Tailwind CSS (if adding new Tailwind utility classes to `thomas-family`, verify they exist in its inline `<style>` block or add them); `aspinall-family` currently uses the Tailwind CDN script.
- **Branch palettes**: Branch CSS classes (`.branch-bg-*`) and `--chart-*` tokens reflect each family's specific branches.

*(Planned architecture note: both repos are expected to split repo-private data into `data.js` and shared UI into `app.js` / `styles.css` in the near future. Once split, keep `app.js` and `styles.css` byte-for-byte identical via feature flags like `hasAudio` / `hasPlacePhotos`.)*

## Sync Workflow

1. **Before editing**: Ensure both repos are up to date (`git pull --rebase` or clone the sibling if missing) and check `git log -n 5 --oneline` in **both** repos so you know if the sibling has recent UI/feature commits that haven't been mirrored yet.
2. **Apply shared changes to both repos**: Make the UI, CSS, icon, or PWA change in the primary repo, then apply the matching change to the sibling repo without touching any private family data.
3. **Verify both repos**:
   - Parse-check inline `<script>` (or `app.js`) and `sw.js` with Node (`new Function(...)` / `node --check`).
   - Validate `manifest.webmanifest` JSON and confirm all referenced icons exist.
   - If modifying `thomas-family` HTML classes, confirm every Tailwind class exists in its inline stylesheet.
4. **Commit & push both**: When the user asks to push, pull `--rebase` and push both repos with matching commit messages.

## Content Quality Check (Per Repo)

- Whenever notable new discoveries, ancestors, places, stories, archival photos, or primary documents are added to a repo, check the **narrative arc** at the top of that repo's **Stories** tab and update it if the new material adds a meaningful chapter, date range, location, or highlight.
- Whenever new ancestral places, residences, parishes, churches, or migration paths are discovered, add them to `PLACES` (with coordinates and linked `people`) and `MIGRATIONS` (where relevant) so the **Places** list, interactive map, and KML export stay complete.
- The People-page imagery icon (`personHasImagery`) is reserved for **true historical imagery** (portraits, scanned wills, certificates, engravings, headstones) — not modern place photos. Tag any modern place photo in `DOC_SCANS` with `"modernPlace": true`.
- Keep `README.md` up to date whenever ancestor/place counts, generation depth, date spans, major branches, or app features change (without referencing the sibling family repository).
- Whenever photos or portraits of people are provided, in addition to adding the full image to their profile (`DOC_SCANS` / `docScans`), also crop a clean square portrait (e.g., `images/avatar_<id>.jpg`) and set `p.avatar` whenever appropriate.

## Parity Audit Procedure

When asked to audit or reconcile drift between the two family apps:
1. Compare `<head>` metadata, favicon, `manifest.webmanifest`, `sw.js`, and `icons/` hashes.
2. Compare CSS tokens and custom classes in `<style>`.
3. Compare JS UI functions (`personRowHTML`, `renderPedigree`, `renderPedigreeTree`, `renderFanChart`, `openPerson`, `switchModalTab`, `renderInteractivePlacesMap`, lightboxes).
4. Report a concise table of differences split into **Drift to fix** vs. **Intentional repo-specific differences**, then sync the approved fixes across both repos.

## Free UK Genealogy Research Sources & Workflows

High-value free primary-source databases and workflows worth checking whenever researching UK ancestors:

- **GOV.UK Probate Calendar** (`probatesearch.service.gov.uk`): Free pre-1967 calendar page images print exact death dates, street addresses, occupations, estate values, and executors' names & relationships (post-1967 entries still give exact death dates & addresses). Great for enriching 1858–1990s ancestors and capturing primary calendar scans.
- **LancashireBMD** (`lancashirebmd.org.uk`) *(and sibling UKBMD county indexes such as CheshireBMD, YorkshireBMD, NorthWalesBMD, etc.)*: Free county BMD indexes that frequently reveal exact church names for marriages and mother's maiden names before 1911 (which GRO/FreeBMD indexes omit).
- **Archive.org Trade Directories** (Kelly's, Slater's, Mannex's, Post Office directories): Free digitized street-by-street and trade listings — ideal for locating Victorian/Edwardian tradespeople, shops, pubs, and exact street addresses.
- **FamilySearch Pre-Filled Deep Links** (`familysearch.org`): The user has a free FamilySearch account signed in with Google on their device. Because remote agents cannot sign into FamilySearch directly, when public sites (FreeBMD, FreeCEN, FreeREG, county OPCs) have gaps, give the user pre-filled search links (`https://www.familysearch.org/search/record/results?q.givenName=...&q.surname=...&q.birthLikeDate.from=...&q.birthLikeDate.to=...&q.anyPlace=...`) so they can tap and send screenshots back. For common names, tighten results with `&q.surname.exact=on` and spouse/parish/collection filters (e.g., `&q.spouseGivenName=...`). Especially valuable for:
  1. **1841–1911 England & Wales Census households** missing from FreeCEN (full sibling lists, exact birth parishes, occupations, in-laws/grandparents in the household).
  2. **Pre-1837 parish baptisms, marriages, and burials** where FreeREG/OPC coverage is patchy.
  3. **Disambiguating common names & brick walls** across consecutive censuses or parish clusters.
  4. **Indexed civil registration, probate, and military leads** to verify against primary sources.

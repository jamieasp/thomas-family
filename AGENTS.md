# Agent Guidelines — Thomas Family Archive

This repository (`jamieasp/thomas-family`) is one of two sibling family tree Progressive Web Apps. Its sibling is `jamieasp/aspinall-family` (mounted at `/home/antigravity/jamieasp/aspinall-family` when both are in the workspace).

## 1. Strict Privacy Boundary
- **Never copy family data between repositories.** All people (`PEOPLE`), places (`PLACES`), migrations, stories, document scans (`DOC_SCANS`), images (`images/`), KML files, and family-specific titles/links belong exclusively to this repository.

## 2. Keep Shared UI, Style, and Functionality in Sync
- Whenever you change **shared UI, styling, layout, icons, favicon, PWA config (`manifest.webmanifest`, `sw.js`, `icons/`), accessibility, or interactive behavior** (People list, Tree/Fan chart, Places map, Modal, Lightbox):
  1. Load the **`family-archive-sync`** skill for the full parity checklist and known intentional differences.
  2. Apply the equivalent change to `/home/antigravity/jamieasp/aspinall-family` in the same task (if it is mounted in the workspace), **without** touching any of its family data.
  3. If a change is intentionally specific to `thomas-family`, note that briefly so the user knows why it was not mirrored.
- Before pushing UI/feature changes, check `git log -n 5 --oneline` on the sibling repo to avoid introducing drift.
- Note: `thomas-family/index.html` uses precompiled inline Tailwind CSS, so verify any newly added utility classes exist in its `<style>` block.

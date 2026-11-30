# ULF R&D Dashboard

### ▶ [View the site](https://universallimbs.github.io/ULF-RD-Dashboard/)

Internal R&D hub for the Universal Limbs Foundation pediatric prosthetic hand
programme, plus a standalone prosthetic-user survey.

Static — no build step. Any file server will do.

```bash
python3 -m http.server 8080
# http://127.0.0.1:8080/index.html
```

## index.html is a vendored export

`index.html` is a design-tool export, vendored into this repo. It is readable
HTML (~38 KB): a single `<style>` block, plain markup with real class names, and
one inline `<script>`. It needs `prosthetic-hand.png` alongside it — unlike the
previous export, it is **not** self-contained.

It is legible enough to edit, but **edits still do not survive a refresh** —
re-exporting overwrites the file wholesale. Anything this repo needs to keep
belongs in the patch list below, so it can be re-applied deliberately.

> **Note:** an earlier export was a ~1.2 MB self-unpacking bundle with inlined
> fonts and generated ids. That is no longer the shape. If you refresh and get a
> file starting `<title>Bundled Page</title>`, the export format has changed
> back and this section needs revisiting.

### Refreshing it

Re-download the published export over `index.html` **and its image**, then
re-apply the local patches below. The publish URL is not recorded here — ask
the R&D lead for the current one.

```bash
curl -sL "<published URL>/"                    -o index.html
curl -sL "<published URL>/prosthetic-hand.png" -o prosthetic-hand.png
```

### The local patches

All reverted by a plain re-fetch. Re-apply after every refresh:

1. **Links & Mins button** — the export points at `anqido.app/social`; this
   repo points it at the team's Links & Mins Google Drive folder.
2. **Ganesh A → Ganesh V** — including the `GA` avatar initials.
3. **Team roster** — the export ships 10 people; this repo carries the union
   with the R&D org chart (24), alphabetised by name, with eight new role keys
   added to the `pt` table.
4. **3D assembly viewer** on the Live reference tab — `assets/js/assembly3d.js`
   plus an `#arm3d` mount and two script tags in `index.html`. The model is
   **authored procedurally**, not imported: no CAD export exists yet, and the
   Thingiverse references could not be licence-checked (their pages sit behind
   a Cloudflare challenge), so copying that geometry would carry unknown
   BY-NC-SA obligations. Every mesh is named with its category code, so when a
   real CAD export arrives you replace `buildAssembly()` with a GLTF load and
   keep everything else — provided the exported meshes carry the same names.

   Mouse: drag to rotate, scroll to zoom, arrow keys to orbit, hover for the
   part. Touch: one finger orbits (both axes), two fingers pinch-zoom, tap a
   part to select it (its card pins to the top of the viewer so a finger never
   covers it), double-tap to reset the view. The viewer sets `touch-action:none`,
   so it captures touch; the page scrolls by swiping outside it. Gestures are
   Pointer Events in `assembly3d.js` and `pointercancel` is handled.
   Falls back to the SVG map below if WebGL is unavailable.

   **Geometry follows printed construction, not smooth primitives.** Phalanges
   are bevelled extrusions with tendon channels and silicone grip pads; joints
   are *flexible hinges* rather than snap pins; the cuff and socket are open
   C-shells with real wall thickness, strap slots and a print seam; the palm is
   a plate with a cavity. That architecture comes from the published design
   notes of the two reference designs — see below.

   **Known gap:** `FST` (fasteners) is hard to hit with the cursor; the screws
   are genuinely tiny. A click-through part list beside the model would fix it.
   The other sixteen parts pick reliably.

### The reference designs and why their geometry is not used

| Thing | Design | Licence |
| --- | --- | --- |
| [4618922](https://www.thingiverse.com/thing:4618922) | **Kinetic Hand** — Free 3D Hands | **CC BY-NC-SA 4.0** |
| [6525526](https://www.thingiverse.com/thing:6525526) | **Waacs arm for e-NABLE** — SandraDermisek (remix, WIP) | CC (variant not shown on page) |

Universal Limbs is a non-profit, which very likely satisfies **NC** — that term
turns on commercial advantage or monetary compensation, not on org type. It does
**not** dispose of the other two:

- **ShareAlike** propagates. Anything derived from that geometry must itself be
  CC BY-NC-SA 4.0, which would permanently attach NC to ULF's own CAD and rule
  out a commercial manufacturing partner later.
- **Attribution** is required wherever it appears.
- The Kinetic Hand carries a further restriction beyond its licence: released
  *"for trial and evaluation purposes only"*, *"not classified as a medical
  device"*, and requires consulting medical professionals before use.

So this model borrows the **documented architecture** — which is published
information — and none of the geometry. If the foundation decides the terms are
acceptable, the Kinetic Hand now ships per-component **STEP files** and that
would give true dimensional fidelity; that is a decision for ULF, not a
default.

5. **Interactive assembly map** (SVG) on the Live reference tab — replaces the
   export's `A - 30 SEPT` / `D - 30 SEPT` pills and its hand photo with an
   inline SVG of the full transradial assembly, terminal device through to the
   biceps cuff. Every part is a real SVG shape, so hovering highlights the
   component itself, dims the rest, and shows category name, part number and
   status from the Category Code Table in `Part Number Standard .pdf`
   (ULF-DOC-001 Rev A §3). See `PARTS` / `OFF_PARTS` in the inline script.

   Directly under the 3D view, the **§3 Category Code Table** itself is shown
   (every `.pnsBody`; it appears on both the Live and CAD tabs): the 17 codes
   in the standard's order (`STD_CODES`), with names and an editable status
   dropdown pulled from `PARTS` / `OFF_PARTS`, so it follows EN/PT. Proposed
   codes are deliberately left out of it.

   **Five codes are proposed, not yet in the table.** Per §9 a new category must
   be added to the master table before use, so these are marked in the UI with
   a *proposed code* warning until that happens:

   | Code | Part | Named after |
   | --- | --- | --- |
   | `FRM` | Forearm shell | anatomy (antebrachium) |
   | `ELB` | Elbow hinge | anatomy |
   | `BIC` | Biceps cuff | anatomy |
   | `STR` | Strap | function |
   | `HSG` | Cable housing | function (Bowden conduit) |

(1) and (2) are find-and-replace:

```bash
python3 - <<'EOF'
s = open('index.html', encoding='utf-8').read()
s = s.replace('https://anqido.app/social',
              'https://drive.google.com/drive/folders/1L1xmF_FwWWys2wUZuGS2w5rsVaPhggEJ')
s = s.replace('<div class="avatar">GA</div><div class="person-name">Ganesh A</div>',
              '<div class="avatar">GV</div><div class="person-name">Ganesh V</div>')
open('index.html', 'w', encoding='utf-8').write(s)
EOF
```

(3) and (4) are not — see `git log -p -- index.html` for those commits to
re-derive them.

**Part statuses live in one place:** the `wip` flag on each entry in the `PARTS`
array. Moving a part from not-started to in-progress is a `wip:0` → `wip:1` edit;
colour, legend and tooltip all follow.

**No longer needed:** the previous export carried a `github.com/…` link that had
to be repointed. This one has no GitHub link at all.

### How the export does EN/PT

English lives inline in the markup on `data-i18n` elements; the script harvests
it into `COPY.en` at load. Only Portuguese is stored, as an override table
(`COPY.pt`). So **adding a person means adding the English inline and a `pt`
entry** — there is no `en` table to update.

### What the export currently ships

Department tabs **R&D · P&R · Finance · ULF**, an EN/PT switch, reference tabs
(**Waacs · YaleHand · Softfoot Pro · UL arm · Live**), a *Baseline* panel, the
team strip, and **Download / Upload / Links & Mins** buttons.

The export is re-cut without notice and has changed shape substantially more
than once — a seven-tab hub, then a five-tab bundle, now this. Treat any
description here as a snapshot, not a contract.

## The survey is hand-authored

`prosthetic-user-survey.html` is real source and the only page you edit
normally. It uses:

| File | Role |
| --- | --- |
| `assets/css/dashboard.css` | Glass design system — now used **only** by the survey |
| `assets/js/i18n.js` | EN/PT strings + the swap engine |
| `assets/js/i18n-survey.js` | Survey-only strings, merged via `ulfI18n.extend()` |
| `assets/js/config.js` | `submissionEndpoint` for the Apps Script web app |
| `assets/js/submit.js` | Shared POST transport |

Script order matters: `config.js → submit.js → i18n.js → i18n-survey.js`, then
the page's own inline script calls `ulfI18n.init()`.

Strings opt in with `data-i18n` / `data-i18n-attr`; JS reads through
`window.ulfI18n.t()`. `ulfI18n.en()` always resolves English — use it for values
leaving the browser so a Sheet column stays in one language.

The Portuguese in `i18n.js` is mixed: the base came from the vendored bundle and
is European (`ficheiro`, `equipa`), while the survey strings are Brazilian
(`arquivo`). Both are correct Portuguese; picking one is an open decision.

## Form submissions

The survey posts to a Google Apps Script web app — Apps Script, Sheets, Drive
and Gmail, all on the Workspace for Nonprofits plan. No server, no Cloud project.

```
browser  ->  Apps Script web app  ->  Drive file + Sheet row + email
```

`google-apps-script.gs` also still carries handlers for `deliverable`,
`download` and `upload` submissions. Those were used by the previous
hand-built dashboard; **nothing in the vendored bundle calls them.** They are
kept because they are working, tested code and the Sheets exist, but they are
currently unreachable from the UI.

### Setup

1. Create the Sheets you need — at minimum one for survey responses.
2. Paste `google-apps-script.gs` into a new Apps Script project.
3. **Project Settings → Script properties**:

   | Property | Value |
   | --- | --- |
   | `SURVEY_SHEET_ID` | id of the survey Sheet |
   | `DELIVERABLE_SHEET_ID` | deliverables Sheet (only if you re-expose that form) |
   | `DOWNLOAD_SHEET_ID` | download-responses Sheet (likewise) |
   | `DELIVERABLE_PARENT_FOLDER_ID` | Drive folder submissions file under |
   | `REVIEWERS_JSON` | reviewer id → name/email map; `setup()` prints a template |
   | `FALLBACK_REVIEWER_EMAIL` | receives anything misrouted |

   Optional: `ALLOWED_MAIL_DOMAINS` (default `universallimbs.com`),
   `DAILY_SUBMISSION_CAP` (default 200), `ACK_SUBMITTERS` (default true).

4. Run `setup()` and read the log — it lists what is still missing.
5. **Deploy → New deployment → Web app**, *Execute as* **Me**, *Who has access*
   **Anyone**. Put the `/exec` URL in `assets/js/config.js`.

Until that is set the survey says so plainly rather than failing silently.

### Why there is no shared secret

A static site cannot keep one — it would sit in readable JavaScript. The browser
sends a reviewer **id**, never an address; Apps Script resolves it against
`REVIEWERS_JSON` on its own side, so the endpoint can only mail people on that
allowlist. It is public and rate-limited: per-minute and per-day caps, a
honeypot field, and a file-size ceiling.

## Unreferenced assets

`testbench-architecture.webp`, `yale-multigrasp.png`, `waacs-basis.png`,
`softfoot-pro.jpg`, `ulf-prosthetic-render.*`, `ulf-product-demo-poster.jpg` are
no longer referenced by any page — the bundle inlines its own images. They are
kept because they are original programme artifacts, not regenerable.
`ul-logo.png` is used by the survey; `prosthetic-hand.png` by the hub export.

## Documentation

- [UI_UX_doc.md](UI_UX_doc.md) — design tokens (survey/`dashboard.css` only)
- [project_structure.md](project_structure.md) — repository layout
- [rules.md](rules.md) · [workflow.md](workflow.md) · [implementation.md](implementation.md) · [bugtracking.md](bugtracking.md) · [generate.mdc](generate.mdc)

## Branching

- `main` — production, published via GitHub Pages, deploys on every push.
- `develop` — working branch; PR into `main` when ready.

## Continuous checks

`.github/workflows/link-checker.yml` flags internal links to missing files and
Google Docs/Drive/Forms links not scoped to a `universallimbs.com` account.

## Updating the CAD tab

Export the assembly from SolidWorks as STEP, copy it into `assets/cad/`
(replace the old file or add a new name), commit and push to `main`.
`.github/workflows/cad-convert.yml` converts every STEP file there into a
lightweight `<name>.model.json` plus `manifest.json` and commits them back;
the CAD tab shows the newest export (by the date in the STEP header). Run
`git pull` afterwards to pick up the bot's commit. Deleting a STEP file also
removes its converted model.

To convert locally instead (Node 20):
`npm install --no-save --prefix .github/scripts occt-import-js@0.0.23 && node .github/scripts/step_to_model.mjs`

# ELAN E-learning for researchers

A step-by-step online course for researchers who want to work with **ELAN** data
(Extramuraal LUMC Academisch Netwerk — routine care data from the Leiden / The Hague region).
The course follows a research project from first idea to publication, in eight phases.

**Live site:** https://aidankl.github.io/ELAN-e-learning/
**Language of the course:** Dutch

> This README is for maintainers and editors. It does not appear on the website.

---

## What it is

- **Linear course in 8 phases.** Each phase explains what to do, what you need, and what to watch out for.
- **Three layers per phase.** A short core summary that is always visible, practical steps per subsection, and collapsible background for those who want depth.
- **Checklist gate.** Each phase ends with a checklist. The *Next phase* button unlocks once every item is ticked. Progress is stored in the visitor's own browser only.
- **Two audiences.** Researchers go through all eight phases. Policy staff usually only need phases 1 and 2; those phases are written to stand on their own.

| Phase | Topic | In short |
|---|---|---|
| 1 | Orientation & idea | What ELAN makes possible; shaping a research idea |
| 2 | Development | From research question to data request |
| 3 | Preparation | Approvals and access |
| 4 | Start | Data access and data delivery |
| 5 | Execution | Data exploration and preprocessing |
| 6 | Analysis | Statistical analysis on ELAN and/or CBS data |
| 7 | Completion | Archiving, ownership, formally closing data use |
| 8 | Dissemination | Reporting results and citing ELAN / CBS |

Reference pages (FAQ, contacts, checklists, scripts) sit alongside the phases.

---

## How it works

```mermaid
flowchart LR
    A["content/<br/>editable YAML"] --> B["scripts/build_content.py"]
    B --> C["docs/<br/>generated pages"]
    C --> D["GitHub Actions<br/>mkdocs build"]
    D --> E["GitHub Pages<br/>live site"]
    F["/admin/ editor"] -- "saves via GitHub token" --> A
```

- All content lives in **`content/`**, one YAML file per phase.
- On every push to `main`, GitHub Actions converts `content/` into `docs/` and publishes the site (1–2 minutes).
- **Never edit `docs/` by hand.** It is overwritten on every build.

Built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), hosted on GitHub Pages, in LUMC blue (`#003070`).

```
content/
  modules/            8 phases + welcome page, one file each
  naslag/             FAQ, contacts, checklists, scripts
scripts/
  build_content.py    converts content/ into docs/
docs/                 GENERATED — do not edit
  admin/              editor (password screen + editor)
  javascripts/        checklist gate, phase progress
mkdocs.yml            site configuration and menu
.github/workflows/
  deploy.yml          build + publish on push to main
```

---

## Editing content

**Option A — Editor (recommended):** go to `/admin/` on the live site, enter the password, choose a phase, edit, click *Opslaan & publiceren*. Password: ask the maintainer.

**Option B — GitHub web:** open a file in `content/`, click the pencil icon, edit, *Commit changes*.

Either way, the site rebuilds itself within a few minutes.

Open gaps in the content are marked `NOG-AAN-TE-VULLEN`. Search `content/` for that term to find them.

<details>
<summary><strong>Editor: one-time GitHub token setup</strong></summary>

Saving from the editor requires a personal GitHub token (once per maintainer):

1. GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
2. Repository access: only this repository.
3. Permissions → Contents: **Read and write**.
4. Paste the token in the editor the first time you save.

The token stays in your own browser (button *Beheersleutel…* top right to change or remove it). Without a token you can view everything but save nothing.

The password screen is a threshold, not security. Real write protection comes from the token (GitHub permissions).

To change the password: replace the SHA-256 hash in `docs/admin/index.html` (instructions in the file's comments).

</details>

<details>
<summary><strong>Editing with GitHub Desktop (larger changes)</strong></summary>

1. GitHub Desktop → **File → Clone repository** → `AidanKl/ELAN-e-learning`.
2. Edit files in `content/` with any editor.
3. Back in GitHub Desktop: write a commit message → **Commit to main** → **Push origin**.

Optional local preview (requires Python). Open a terminal via **Repository → Open in Command Prompt/Terminal**:

```
pip install mkdocs-material pyyaml
python scripts/build_content.py
mkdocs serve
```

Then open `http://127.0.0.1:8000`.

</details>

<details>
<summary><strong>Content file structure</strong></summary>

Each phase file has these fields: `volgorde`, `menutitel`, `titel`, `toon_balk`, `intro`, `benodigdheden`, `subhoofdstukken`, `naslag`.

Block types: `tekst`, `tip`, `letop`, `valkuil`, `todo`, `code`, `inklap`, `tabel`, `diagram`.
Adding a new block type requires changes in two places: `scripts/build_content.py` and `docs/admin/app.js`.

**Subsection fields:**

- `subtitel` — required, subsection title.
- `kernzin` — one sentence, always visible. **Do not leave empty**, otherwise the reader sees only a heading and a button.
- `uitklap_label` — button text. Empty = "Uitwerking tonen". Concrete works better, e.g. "De 7 stappen bekijken".
- `open` — `true` = subsection starts expanded. Use sparingly.

The welcome page (`00`) never collapses.

</details>

<details>
<summary><strong>Checklist gate and phase progress</strong></summary>

**Checklist gate.** Checklist items per phase live in `docs/javascripts/checklist-data.js`. Remove a phase from that file to hide its gate. Progress is stored in the visitor's browser (`localStorage`, key `elan-checklist-XX`); there is no central registration.

**Phase progress bar** (top of each phase), based on the same checklist data:

- empty = nothing ticked
- half filled = partly ticked
- check mark = all ticked
- dark blue + ring = current phase

A counter below the bar shows e.g. "3 van 8 fasen afgerond". Logic: `docs/javascripts/fase-voortgang.js`. Style: `docs/stylesheets/extra.css`.

</details>

<details>
<summary><strong>Adding a new phase</strong></summary>

1. Create a new file in `content/modules/`, e.g. `09-nieuwe-fase.md` (copy an existing phase as a starting point).
2. Give it a unique `volgorde` number (e.g. `"09"`). The menu updates automatically.
3. Optional: add checklist items in `checklist-data.js` under the same key (`"09"`).

</details>

<details>
<summary><strong>Diagram templates (block type <code>diagram</code>)</strong></summary>

Paste SVG into a `diagram` block. The classes adapt to light and dark mode automatically (see the `.edia` rules in `extra.css`).

Available classes: `ebox` (default), `ebox-accent` (dark blue, white text), `ebox-groen` / `ebox-geel` / `ebox-rood` (status), `ebox-neutraal` (grey), `et` (title text), `ets` (subtext), `earr` (arrow line), `epijlkop` (arrowhead, inside `<marker>`).

**Process arrow (steps in sequence, one highlighted):**

```html
<svg viewBox="0 0 640 84" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Vier processtappen na elkaar">
  <defs>
    <marker id="epijl" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path class="epijlkop" d="M0 0 L10 5 L0 10 z"/>
    </marker>
  </defs>
  <rect class="ebox" x="4" y="17" width="128" height="50" rx="4"/>
  <text class="et" x="68" y="39" text-anchor="middle">Stap 1</text>
  <text class="ets" x="68" y="55" text-anchor="middle">korte toelichting</text>
  <path class="earr" d="M136 42 H162" marker-end="url(#epijl)"/>
  <rect class="ebox" x="170" y="17" width="128" height="50" rx="4"/>
  <text class="et" x="234" y="39" text-anchor="middle">Stap 2</text>
  <text class="ets" x="234" y="55" text-anchor="middle">korte toelichting</text>
  <path class="earr" d="M302 42 H328" marker-end="url(#epijl)"/>
  <g class="ebox-accent">
    <rect x="336" y="17" width="128" height="50" rx="4"/>
    <text class="et" x="400" y="39" text-anchor="middle">Stap 3</text>
    <text class="ets" x="400" y="55" text-anchor="middle">korte toelichting</text>
  </g>
  <path class="earr" d="M468 42 H494" marker-end="url(#epijl)"/>
  <rect class="ebox" x="502" y="17" width="128" height="50" rx="4"/>
  <text class="et" x="566" y="39" text-anchor="middle">Stap 4</text>
  <text class="ets" x="566" y="55" text-anchor="middle">korte toelichting</text>
</svg>
```

**Decision tree (yes/no paths, merging):**

```html
<svg viewBox="0 0 640 250" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Keuzeboom met ja- en nee-pad">
  <defs>
    <marker id="epijl2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path class="epijlkop" d="M0 0 L10 5 L0 10 z"/>
    </marker>
  </defs>
  <g class="ebox-accent">
    <rect x="216" y="8" width="208" height="44" rx="4"/>
    <text class="et" x="320" y="27" text-anchor="middle">Vraag of voorwaarde</text>
    <text class="ets" x="320" y="43" text-anchor="middle">waar hangt de keuze van af?</text>
  </g>

  <path class="earr" d="M320 52 V78 H120 V100" marker-end="url(#epijl2)"/>
  <path class="earr" d="M320 52 V78 H520 V100" marker-end="url(#epijl2)"/>
  <text class="ets" x="212" y="74" text-anchor="middle">ja</text>
  <text class="ets" x="428" y="74" text-anchor="middle">nee</text>

  <rect class="ebox-groen" x="16" y="106" width="208" height="44" rx="4"/>
  <text class="et" x="120" y="125" text-anchor="middle">Route A</text>
  <text class="ets" x="120" y="141" text-anchor="middle">wat je dan doet</text>

  <rect class="ebox-geel" x="416" y="106" width="208" height="44" rx="4"/>
  <text class="et" x="520" y="125" text-anchor="middle">Route B</text>
  <text class="ets" x="520" y="141" text-anchor="middle">wat je dan doet</text>

  <path class="earr" d="M120 150 V176 H320 V196" marker-end="url(#epijl2)"/>
  <path class="earr" d="M520 150 V176 H320 V196" marker-end="url(#epijl2)"/>

  <rect class="ebox" x="216" y="202" width="208" height="40" rx="4"/>
  <text class="et" x="320" y="227" text-anchor="middle">Vervolgstap</text>
</svg>
```

**Timeline (four milestones):**

```html
<svg viewBox="0 0 640 120" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Tijdlijn met vier mijlpalen">
  <line class="earr" x1="20" y1="60" x2="620" y2="60"/>
  <circle class="ebox-accent" cx="80" cy="60" r="9"/>
  <text class="et" x="80" y="40" text-anchor="middle">Mijlpaal 1</text>
  <text class="ets" x="80" y="88" text-anchor="middle">wat, en wanneer</text>
  <circle class="ebox" cx="253" cy="60" r="9"/>
  <text class="et" x="253" y="40" text-anchor="middle">Mijlpaal 2</text>
  <text class="ets" x="253" y="88" text-anchor="middle">wat, en wanneer</text>
  <circle class="ebox" cx="427" cy="60" r="9"/>
  <text class="et" x="427" y="40" text-anchor="middle">Mijlpaal 3</text>
  <text class="ets" x="427" y="88" text-anchor="middle">wat, en wanneer</text>
  <circle class="ebox" cx="600" cy="60" r="9"/>
  <text class="et" x="600" y="40" text-anchor="middle">Mijlpaal 4</text>
  <text class="ets" x="600" y="88" text-anchor="middle">wat, en wanneer</text>
</svg>
```

</details>

---

Funded by ZonMw · LUMC
Maintainer: Aidan Kloots · a.a.m.kloots@lumc.nl

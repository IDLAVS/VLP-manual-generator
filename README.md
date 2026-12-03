# VLP Manual Generator — Redesigned Workspace

[![CI](https://github.com/IDLAVS/VLP-manual-generator/actions/workflows/ci.yml/badge.svg)](https://github.com/IDLAVS/VLP-manual-generator/actions/workflows/ci.yml)
[![Docker Publish](https://github.com/IDLAVS/VLP-manual-generator/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/IDLAVS/VLP-manual-generator/actions/workflows/docker-publish.yml)
[![Image](https://img.shields.io/badge/ghcr.io-idlavs%2Fvlp--manual--generator-2496ED?logo=docker&logoColor=white)](https://github.com/IDLAVS/VLP-manual-generator/pkgs/container/vlp-manual-generator)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)

A self-contained, **air-gapped** authoring studio for **VMware Lab Platform (VLP)** manuals. Write or paste lab content, format it with semantic VLP building blocks, check it in a live VLP preview, and export clean HTML, `content.xml`, or a complete `.zip` package — with no AI, no CDNs, and no internet access required.

This repository is a fork of **[BalbyyO/VLP-manual-generator](https://github.com/BalbyyO/VLP-manual-generator)** with a **redesigned user interface**. The formatting engine, server, and file formats are unchanged, so everything you create here is fully compatible with the upstream project.

---

## Contents

- [What's different in this fork](#whats-different-in-this-fork)
- [Quick start with Docker (ghcr.io)](#quick-start-with-docker-ghcrio)
- [Local development](#local-development)
- [Configuration](#configuration)
- [Using the workspace](#using-the-workspace)
- [Compatibility with upstream](#compatibility-with-upstream)
- [Project structure](#project-structure)
- [CI & image publishing](#ci--image-publishing)
- [Credits & license](#credits--license)

---

## What's different in this fork

The upstream app packs many toolbars, badges and `?` buttons into one screen. This fork reorganises it into a calm, high-contrast **two-pane workspace** — editor on the left, live VLP preview on the right — with a collapsible structure sidebar and progressive disclosure everywhere else.

| Area | Redesign |
| --- | --- |
| **Top bar** | Only global actions stay visible: title & version, save status, **Undo / Redo**, **Dark / Light + Glass** theme switcher, **Import XML / ZIP**, **Export ▾**, and your **profile pill** (avatar, name, role). The profile menu holds Account & Settings, Templates & Button Guide, Syntax Help, Report Bug and layout controls. |
| **Structure sidebar** | Collapses to an **icon rail** or hides completely (`Ctrl+\`), and is drag-resizable. Package name, language and total pages sit in a collapsible **Package Settings** section; tree rows have clear active states, keyboard navigation and a compact `⋯` menu (Move Up / Move Down / Delete). |
| **Editor** | One sticky, single-row toolbar. Mode-specific blocks (Course H1, Banner, Tables, Purpose, VM Creds, Step Row, Context, Terminal, Image) are in an **Insert ▾** menu; per-button `?` helpers are replaced by hover tooltips and a single **Syntax Help** drawer. Form sections are **collapsible accordions** (one open at a time), heavy sections **pop out** into a wide panel while the preview stays visible, and step cards **collapse** to a one-line summary. |
| **Live preview** | Dedicated pane with **Live VLP Preview / HTML / Node XML** tabs, width presets, the **VLP color theme** selector (e.g. *Crimson & Slate*) and the Light / VLP Dark toggle. Drag to resize, **expand** to full width, or **collapse** to a slim rail (`Ctrl+.`). The footer keeps the image-path selector, character count and **Copy VLP HTML**. |
| **Themes & contrast** | Crisp **Dark** (default) and **Light** modes plus an optional translucent **Glass** surface style. Measured contrast: body text 14.5:1 (dark) / 17.9:1 (light), secondary text 8.2:1, input borders ≥ 3:1, visible focus rings. |
| **Small screens** | Below 1024 px the panes become **Structure / Editor / Preview** tabs with no horizontal scrolling. |

Layout, theme and section preferences are remembered per browser (`localStorage`); nothing extra is written into your manuals.

---

## Quick start with Docker (ghcr.io)

The image listens on **port `8080`** inside the container (`EXPOSE 8080`) and stores all data in the **`/data`** volume. Images are published for `linux/amd64` and `linux/arm64`.

### 1. Pull the image

```bash
docker pull ghcr.io/idlavs/vlp-manual-generator:latest
```

### 2. Run it

```bash
docker run -d \
  --name vlp-manual-generator \
  -p 8080:8080 \
  -v vlp-data:/data \
  --restart unless-stopped \
  ghcr.io/idlavs/vlp-manual-generator:latest
```

PowerShell (one line):

```powershell
docker run -d --name vlp-manual-generator -p 8080:8080 -v vlp-data:/data --restart unless-stopped ghcr.io/idlavs/vlp-manual-generator:latest
```

Open **http://localhost:8080**. On first launch you'll be asked to create the **administrator account** (or pre-create it with `ADMIN_EMAIL` / `ADMIN_PASSWORD`, see [Configuration](#configuration)).

To use a different host port, change only the left side of the mapping, e.g. `-p 3000:8080` → http://localhost:3000.

### Hardened run (matches `docker-compose.yml`)

```bash
docker run -d \
  --name vlp-manual-generator \
  -p 8080:8080 \
  -v vlp-data:/data \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop ALL \
  --cap-add CHOWN --cap-add DAC_OVERRIDE --cap-add FOWNER --cap-add SETUID --cap-add SETGID \
  --security-opt no-new-privileges:true \
  --pids-limit 256 \
  --restart unless-stopped \
  ghcr.io/idlavs/vlp-manual-generator:latest
```

The container starts as root only long enough to fix `/data` ownership, then drops to the unprivileged `vlp` user (UID/GID `10001`).

### Docker Compose

The repository's [`docker-compose.yml`](./docker-compose.yml) maps `8080:8080`, stores data in `./data`, and applies the hardening above:

```bash
docker compose pull
docker compose up -d
```

Without cloning, save this as `docker-compose.yml` and run the same two commands:

```yaml
services:
  vlp-manual-generator:
    image: ghcr.io/idlavs/vlp-manual-generator:latest
    container_name: vlp-manual-generator
    ports:
      - "8080:8080"
    environment:
      - PORT=8080
      - DATA_DIR=/data
    volumes:
      - ./data:/data
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - FOWNER
      - SETUID
      - SETGID
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    pids_limit: 256
    restart: unless-stopped
```

### Image tags

| Tag | Meaning |
| --- | --- |
| `latest` | Latest build of `main` |
| `0.3.7-beta` | App version from `package.json` (moves to the newest `main` build of that version) |
| `sha-<7 chars>` | Exact commit, e.g. `sha-44ad434` — pin this for reproducible deployments |

### Air-gapped hosts

On a connected machine, save the image to a file, copy it across, and load it:

```bash
docker pull ghcr.io/idlavs/vlp-manual-generator:latest
docker save -o vlp-manual-generator.tar ghcr.io/idlavs/vlp-manual-generator:latest
# copy the .tar to the offline host, then:
docker load -i vlp-manual-generator.tar
```

The app itself makes no outbound network requests.

### Health check & updates

```bash
curl http://localhost:8080/api/health     # {"ok":true,"version":"0.3.7-beta",...}
docker pull ghcr.io/idlavs/vlp-manual-generator:latest && docker rm -f vlp-manual-generator   # then re-run step 2
```

Your manuals, accounts and images live in the `/data` volume and survive container updates. **Back up `/data`** — it includes `.secret_key`, which encrypts stored personal data.

---

## Local development

Requirements: **Node.js 22+** and **npm** (or Docker).

```bash
git clone https://github.com/IDLAVS/VLP-manual-generator.git
cd VLP-manual-generator
npm install
npm start
```

The server listens on **http://localhost:8080** (override with `PORT`) and stores data in `./data` (override with `DATA_DIR`). There is no build step: edit files in `public/` and reload the browser.

Run the verification suite (formatter, XML round-trips, exports, auth, security and UI contract checks):

```bash
npm test
```

### Build and run from source with Docker

```bash
docker compose up -d --build
```

This builds the image from the local `Dockerfile`, tags it `ghcr.io/idlavs/vlp-manual-generator:latest`, and starts it on port `8080`. Stop it with `docker compose down`.

### Keeping up with upstream

```bash
git remote add upstream https://github.com/BalbyyO/VLP-manual-generator.git   # once
git fetch upstream
git merge upstream/main
```

---

## Configuration

All settings are optional environment variables.

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `8080` | HTTP port the server listens on. In Docker keep `8080` and change the host side of `-p` instead. |
| `DATA_DIR` | `/data` (Docker), `./data` (local) | Where accounts, sessions, projects, images and the encryption key are stored. |
| `APP_SECRET_KEY` | auto-generated | Master key (≥ 32 characters) for encrypting stored personal data. If unset, a random key is created in `DATA_DIR/.secret_key`. |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | — | Pre-create the first administrator on an empty data directory (password ≥ 8 characters). Otherwise you create it in the browser on first launch. |
| `ADMIN_USERNAME`, `ADMIN_NAME` | from email / `Administrator` | Optional details for the pre-created administrator. |
| `TRUST_PROXY` | `false` | Set to `true` when running behind a reverse proxy or TLS terminator. |

Example:

```bash
docker run -d -p 8080:8080 -v vlp-data:/data \
  -e ADMIN_EMAIL=admin@lab.local -e ADMIN_PASSWORD='change-me-please' \
  ghcr.io/idlavs/vlp-manual-generator:latest
```

---

## Using the workspace

1. **Start a manual** — import an existing VLP `content.xml` or `.zip` (**Import XML / ZIP**), load a sample from **profile menu → Templates & Button Guide → Reference Manuals**, or build one from the sidebar (add chapters and pages).
2. **Pick a page mode** — **Course Overview** (header, banner, paragraphs, tables, purpose & credential callouts), **Procedural Steps** (numbered VLP lab table with context, tables, VM credentials, terminal output and inline screenshots), or **Raw / Imported** (legacy HTML kept verbatim until you convert it).
3. **Format** — select text and use the toolbar, a shortcut, or markup: `**UI Target**` or `[ui]…[/ui]`, `` `command` ``, `[[Key]]`. Paste screenshots straight into a step with `Ctrl+V`. Raw numbered text can be turned into steps with the built-in **Raw Text → Procedural Steps Converter**.
4. **Check** — the live preview updates as you type; switch Light / VLP Dark and the VLP split-screen widths.
5. **Export** — **Copy VLP HTML** for a single page, or **Export ▾** for `content.xml`, the VLP `.zip` package, or student documents (`.pdf`, `.html`, `.mdx`, `.rtf`, print).

Work is auto-saved to both the browser and the server. Accounts support offline TOTP MFA, multiple projects, snapshots and shared team manuals.

### Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+Z` / `Ctrl+Y` (`Ctrl+Shift+Z`) | Undo / redo |
| `Ctrl+B` / `Ctrl+I` / `Ctrl+U` | Bold / italic / underline |
| `Ctrl+Shift+S` | Strikethrough |
| `Ctrl+V` in a step | Paste a screenshot inline |
| `Ctrl+\` | Show / hide the structure sidebar |
| `Ctrl+.` | Show / hide the preview pane |
| `Esc` | Close the open menu or drawer |

---

## Compatibility with upstream

- **Same engine and server.** `public/vlp-formatter.js` (HTML/XML generation, parsing, consolidation, templates) and `server.js` (API, ZIP and document exports, auth, persistence) are identical to upstream `v0.3.7-beta`.
- **Same formats.** `content.xml`, VLP `.zip` packages, copied HTML and student exports are interchangeable with the upstream app.
- **Same data directory.** A `/data` volume from the upstream container works with this image and vice versa.
- **Verified.** The redesign was checked by running upstream `main` and this fork side by side on the bundled Annex B (ZIP) and Annex C (XML) manuals — every page's generated HTML, Node XML and preview, the `content.xml` export, and the ZIP / HTML / RTF export payloads matched exactly.

The in-app **Report Bug** button opens the upstream issue tracker. For problems with this fork's interface, please use [this repository's issues](https://github.com/IDLAVS/VLP-manual-generator/issues).

---

## Project structure

```text
server.js                  Express server: API, auth/MFA, persistence, ZIP & document exports
public/
  index.html               Workspace markup (icon sprite inline, no external assets)
  styles.css               Design tokens & styles (Dark / Light / Glass)
  ui-shell.js              Presentation-only behaviour: panes, resizers, accordions, drawers, menus, tooltips
  app.js                   Editor state, rendering, import/export wiring, account panels
  vlp-formatter.js         Deterministic VLP formatting engine (shared with the server)
test/verify.js             Verification suite (npm test)
dsac.annexb.lab01-en/      Sample manual (also loadable in the app)
dsac.annexc.lab01-en/      Sample multi-chapter manual for consolidation
docs-site/                 Upstream Docusaurus documentation (screenshots show the original layout)
Dockerfile                 Hardened multi-stage image (non-root, Alpine)
docker-compose.yml         Hardened Compose service (pull or build)
.github/workflows/         CI and ghcr.io publishing
```

---

## CI & image publishing

| Workflow | Runs on | What it does |
| --- | --- | --- |
| [`ci.yml`](./.github/workflows/ci.yml) | push / PR to `main` | `npm test`, `npm audit`, docs build, air-gapped non-root container smoke test |
| [`docker-publish.yml`](./.github/workflows/docker-publish.yml) | push to `main`, manual | Runs `npm test`, builds the image, smoke-tests `/api/health` on port 8080, then pushes `linux/amd64` + `linux/arm64` to `ghcr.io/idlavs/vlp-manual-generator` |

Publishing authenticates with the built-in `GITHUB_TOKEN` (`contents: read`, `packages: write`), so no secrets are needed. To publish manually: **Actions → Docker Publish (ghcr.io) → Run workflow**, or:

```bash
gh workflow run docker-publish.yml --repo IDLAVS/VLP-manual-generator
```

---

## Credits & license

- Original project, formatting engine and server: **[BalbyyO/VLP-manual-generator](https://github.com/BalbyyO/VLP-manual-generator)** by BalbyyO. Detailed upstream documentation, release notes and security policy live there and in [`SECURITY.md`](./SECURITY.md) / [`CONTRIBUTING.md`](./CONTRIBUTING.md).
- Interface redesign: **[IDLAVS/VLP-manual-generator](https://github.com/IDLAVS/VLP-manual-generator)**.

Released under the [MIT License](./LICENSE); the original copyright notice is retained.

---
name: omar-portfolio-db
description: Authoritative guide for editing, adding, or swapping content in Omar Tariq's pluggable portfolio database (`public/portfolio_db/`). Covers exact JSON schemas, asset paths, preferred image formats/resolutions, color palette, typography, and hard UI rules.
---

# Omar Tariq Portfolio Database (`portfolio_db/`)

This folder is the **single source of truth** for all content displayed on Omar Tariq's portfolio. Any AI agent or human can edit these JSON files—or host this folder elsewhere and point the site at it—without touching HTML, CSS, or JavaScript.

## 1. How to Plug In a Remote or Custom Database

`public/scripts/db.js` exposes `window.PortfolioDB`:
- **Default (local)**: loads from `portfolio_db/<file>.json`
- **URL override**: append `?db=https://your-host.com/portfolio_db` to the site URL
- **Global config**: set `window.PORTFOLIO_DB_BASE = "https://your-host.com/portfolio_db"` before `scripts/db.js` loads

## 2. Folder Layout & Collection Schemas

| File | Website Section | Top-Level Shape | Key Fields |
|---|---|---|---|
| `manifest.json` | Metadata & Owner Info | Object | `owner.{name, handle, email, linkedin, github}`, `collections` |
| `posts.json` | **News & Posts** (TV Billboards) | Array of Objects | `title`, `date`, `summary`, `linkedinUrl`, `embeds[]` |
| `education.json` | **Education** (Buildings + Frames) | Array of Objects | `id`, `institution`, `program`, `period`, `grade`, `story`, `centerpieceType` (`"building"` \| `"pedestal"`), `centerpieceImage`, `frames[]` (`image`, `caption`) |
| `projects.json` | **Projects** (Minecraft Painting Wall) | Array of Objects | `id`, `title`, `period`, `category`, `description`, `tags[]`, `linkedinUrl`, `image` (optional; omit or `""` for procedural vintage pattern) |
| `experiences.json` | **Experiences** (Minecraft Book & Quill) | Array of Objects | `organization`, `role`, `period`, `description`, `linkedinUrl` (unified: jobs, volunteering, organizations — no category filter) |
| `awards.json` | **Awards & Certificates** (3D Pyramid Conveyor) | Array of Objects | `title`, `issuer`, `date`, `category` (`"award"` \| `"certificate"`), `description`, `linkedinUrl`, `image` (optional), `crateStyle` |
| `skills.json` | **Skills & Languages** (Brain Constellation) | Object `{ linkedinUrl, skills[], languages[] }` | `skills[]`: `name`, `cluster` (`"ai"` \| `"eng"` \| `"web"` \| `"creative"` \| `"lead"`), `weight` (`1.8`–`3.0`); `languages[]`: `name`, `code`, `level`, `color` |
| `recommendations.json` | **Recommendations** (Egyptian Passport Visas) | Array of Objects | `name`, `headline`, `date`, `relation`, `text`, `stamp`, `stampColor`, `linkedinUrl` |
| `cv.pdf` | **Hero Orbiting CV** (Preview & Download Modal) | PDF File | Always keep updated with Omar's latest tailored/master CV PDF whenever a new CV is generated |

## 3. Preferred Image Formats, Sizes & Resolutions

Always optimize assets before placing them in `public/assets/` so the portfolio stays fast and 60fps:

| Asset Type | Directory | Preferred Format | Max Resolution | Target Size | Notes |
|---|---|---|---|---|---|
| **Cutout Sprites / Characters** (FNAF Omars, Thinking Cat, Head) | `assets/experiences/`, `assets/skills/` | `.webp` (lossy q85–90, alpha) or `.png` | Max height `900px` | `< 120 KB` | Clean transparent background, zero white halo; render via `<div role="img">` CSS `background-image` |
| **Pixel-Art / Platform Sprites** (DAE-V platform, pixel icons) | `assets/mascots/`, `assets/awards/` | `.webp` (**lossless**) or `.svg` (`shape-rendering="crispEdges"`) | `512px–720px` wide | `< 120 KB` | Trim outer transparent padding; never blur pixel art |
| **Project / Education Photos** | `assets/projects/`, `assets/education/` | `.webp` (q82–88) or `.jpg` | Max `1000px` longest edge | `< 180 KB` | Landscape or square fits best inside Minecraft painting frames |
| **Certificate Previews** | `assets/awards/` | `.jpg` or `.webp` | `400px–800px` wide | `< 80 KB` | Real LinkedIn certificates/logos only |

## 4. Visual System & Preferred Colors

- **Background**: `#080808` (void black), `#0a0806` (navbar/footer)
- **Minecraft Dark Oak Wood**: `#53341b` (light plank), `#462b15` (mid), `#382110` (dark), `#160c04` (border/seam)
- **Vintage Brass / Gold Accents**: `#f6df9d` (highlight), `#d8b566` / `#c29a48` (mid), `#8a6928` (shadow)
- **Parchment / Passport Paper**: `#f3e6c6` / `#f2ebd6` with `#1c1106` ink
- **Egyptian Passport Cover**: `#0d4a31` → `#083321` → `#062618` deep emerald with `#e6c675` gold emblem
- **Typography**:
  - Headings / UI / Labels: `'Pixelify Sans', monospace`
  - Body Copy: `'Space Grotesk', system-ui, sans-serif`
  - Quote Meme: `Georgia, 'Times New Roman', serif`

## 5. Strict Rules for AI Agents Editing This Database

1. **Zero Emojis**: Never put emojis in JSON titles, badges, stamps, or UI. Use crisp text or pixel-art SVGs.
2. **Real Data Only**: Never invent placeholder entries; pull verbatim dates, titles, and URLs from Omar's LinkedIn (`https://www.linkedin.com/in/itsomartariq/`) or user-provided files.
3. **Preserve Exact Keys**: Do not rename JSON keys expected by `public/scripts/*.js`. Validate JSON syntax (`python -m json.tool <file>`) after every edit.
4. **No Giant Uncompressed PNGs**: Never drop `> 1 MB` raw PNGs into `public/assets/`; resize and convert to `.webp` first.
5. **Verify Live**: After editing any JSON or asset, hard-refresh the site and confirm zero console/404 errors.

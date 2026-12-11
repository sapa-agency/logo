<p align="center"><img src="guidelines/surfaces.png" width="100%" alt="Sapa logo on paper, ink and yellow"></p>

# Sapa · Logo & Brand Guidelines

The official logo kit for **[Sapa](https://sapa.agency)**: AI agents that bring in customers, done for you.
Use the files in this repo as they are. Don't redraw, retype or recolour the logo.

**[Download all files (.zip)](https://github.com/sapa-agency/logo/archive/refs/heads/main.zip)**, unzip, and pick a file from the folder you need ([file guide](#8-file-guide)).

**Contents:** [The mark](#1-the-mark) · [Versions](#2-versions) · [Colour](#3-colour) · [Clear space](#4-clear-space) · [Minimum size](#5-minimum-size) · [Do and don't](#6-do-and-dont) · [The character](#7-the-character) · [File guide](#8-file-guide)

---

## 1. The mark

Two chat bubbles. **Yellow = the owner says hi, ink = the agent answers.** "Sapa" means "to greet" in Indonesian.

| Part | What it is |
|---|---|
| **Mark** | Two pills (86 × 54 on a 120 grid, radius 27), each with one square "tail" corner (radius 5), offset 34 across and 58 down, 4 apart. The tails point outward, so the pair also reads as a geometric **S**. Turned 180° it is the same shape. |
| **Wordmark** | `sapa` in Fraunces Black (900, opsz 144, SOFT 100, WONK 1), lowercase, tracking −1.5 %, **converted to outlines**. It renders the same everywhere without the font. |
| **Lockup** | Mark + wordmark, horizontal. Never put them together by hand; use a lockup file. |

---

## 2. Versions

| Surface | Lockup | Mark |
|---|---|---|
| **Paper / white (default)** | `01-primary/sapa-lockup-ink` | `01-primary/sapa-mark` |
| **Ink (dark)** | `02-on-color/sapa-lockup-paper` | `02-on-color/sapa-mark-on-ink` |
| **Yellow** | `02-on-color/sapa-lockup-on-yellow` (the owner bubble turns white) | `02-on-color/sapa-mark-on-yellow` |
| **One colour** (stamp, emboss, fax, laser) | `03-mono/sapa-lockup-mono-ink` | `03-mono/sapa-mark-mono-ink`, `sapa-mark-mono-paper` |

- **Lockup** is the default: site header, documents, slides, email signature, invoices.
- **Mark only** for small or square spaces when the name is nearby: avatar, favicon, app icon, watermark.
- **Wordmark only** (`sapa-wordmark-ink`, `sapa-wordmark-paper`) for footers and co-branding rows.
- **Avatar:** `04-icon/sapa-avatar-paper-1024.png` (default) or `sapa-avatar-ink-1024.png`.
- **Site icon:** sapa.agency uses the 3D balloon version: `04-icon/sapa-favicon-3d.svg`, `sapa-favicon-3d-32.png`, `sapa-apple-touch-icon-3d.png`, `sapa-icon-3d-512.png`. The flat icons stay for places that need the plain mark.

Every PNG export already includes the clear space below, on a transparent background. Place it as is; don't crop it.

---

## 3. Colour

<img src="guidelines/palette.png" width="100%" alt="Sapa palette">

| Name | HEX | RGB | Token | Role |
|---|---|---|---|---|
| **Yellow** | `#FFCF33` | 255 207 51 | `--yellow` | The one brand colour. The owner's bubble. A **fill**: text on yellow is ink. |
| **Ink** | `#131318` | 19 19 24 | `--ink` | Text, the agent's bubble, dark grounds |
| **Paper** | `#F4F2EC` | 244 242 236 | `--paper` | Page ground; wordmark and agent bubble on ink |
| White | `#FFFFFF` | 255 255 255 | `--white` | Cards; the owner bubble on yellow |
| Ink 2 | `#5B5F6B` | 91 95 107 | `--ink-2` | Secondary text only, never the logo |

Contrast (WCAG 2): ink on paper 16.5:1, ink on yellow 12.5:1, paper on ink 16.5:1. **Yellow on paper is 1.3:1: never yellow text or yellow lines on paper or white.** No orange anywhere.

---

## 4. Clear space

<img src="guidelines/clearspace.png" width="100%" alt="Clear space around the lockup and the mark">

**x = the height of one bubble.** Keep x empty on every side of the lockup and the mark: no text, image edge, other logo or UI element inside it.

---

## 5. Minimum size

| Version | Screen | Print |
|---|---|---|
| Lockup | 80 px wide | 20 mm wide |
| Mark | 16 px (use `sapa-favicon.svg` / `sapa-favicon-32.png` at favicon size) | 6 mm |
| Wordmark | 56 px wide | 14 mm wide |

Below these sizes the gap between the two bubbles closes up. Use the mark instead of the lockup when the lockup would be smaller than its minimum.

---

## 6. Do and don't

**Do**
- Use the lockup file that matches the surface (paper, ink or yellow).
- Keep the clear space; give the logo a calm, flat ground.
- Turn the mark 180° if a layout needs it (it is point-symmetric). That is the only rotation.

<img src="guidelines/misuse.png" width="100%" alt="Logo misuse examples">

**Don't**
- Stretch, squash, skew or rotate the logo (except the mark by 180°).
- Recolour it, add gradients, outlines, glows or shadows. No orange.
- Retype the wordmark in a live font, or rebuild the lockup by hand.
- Put the ink lockup on yellow (the owner bubble disappears): use `sapa-lockup-on-yellow`.
- Place it on a busy photo or pattern, or behind body text.
- Add a face, hands or arms to the flat logo. Faces belong to the 3D character only (below).

---

## 7. The character

<img src="guidelines/characters.png" width="100%" alt="The Sapa balloon character: eight expressions with debossed faces">

The mark, inflated into a puffy vinyl balloon: comfy, not childish. Every expression is rendered from **one 3D model** (Blender) with the same "excited" vinyl skin, so the set always matches. The faces are **debossed**: pressed into the black vinyl, never printed or glowing on top. **The face lives on the ink (agent) bubble only.**

| Expression | File | Use it for |
|---|---|---|
| hello | `05-character/sapa-face-hello.png` | Greetings, hero, first contact |
| wink | `sapa-face-wink.png` | A tip, a light moment |
| curious | `sapa-face-curious.png` | Questions, discovery, audits |
| thinking | `sapa-face-thinking.png` | Setup in progress, planning |
| excited | `sapa-face-excited.png` | Launches, wins, new leads |
| proud | `sapa-face-proud.png` | Done, results, proof |
| sleepy | `sapa-face-sleepy.png` | Off hours, "runs while you sleep" |
| dizzy | `sapa-face-dizzy.png` | The before: messy inbox, too many DMs |

Faceless poses for big hero objects: `sapa-hello-front`, `sapa-hello-float`, `sapa-hello-tilt` and `sapa-hello-squish` (all from the same 3D model).

Character rules:
- **Never** hands, arms, brows, nose or blush, and **never a face on the yellow bubble**.
- One character per frame, big and cropped by an edge, playing around the content, never behind body text.
- On paper, white or a light yellow wash (the renders carry their own soft contact shadow).
- Motion: gentle float or bob only (6–9 s, eased), paused under reduced motion.

---

## 8. File guide

| Folder | What's inside |
|---|---|
| `01-primary/` | Lockup, mark and wordmark for paper/white grounds (SVG + PNG) |
| `02-on-color/` | Lockup and mark for ink and yellow grounds |
| `03-mono/` | One-colour versions (ink, paper) |
| `04-icon/` | Flat favicon (SVG, 32 px), Apple touch icon, 512 px icon, 1024 px avatars (paper, ink); 3D balloon site icons (`*-3d*`, as on sapa.agency) |
| `05-character/` | Balloon character from one 3D model: 8 expressions with debossed faces + 4 faceless poses (transparent PNG) |
| `guidelines/` | The images on this page |

**SVG** for web and print (scales without loss). **PNG** for slides, docs and anywhere SVG isn't accepted.

The SVGs are generated by `build-logo.py` in the Sapa prototype repo (brand kit, 7 Dec 2026). The character renders come from the Blender model (11 Dec 2026). Questions: [sapa.agency](https://sapa.agency).

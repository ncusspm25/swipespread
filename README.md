<p align="center">
  <img src="assets/hero.png" alt="SwipeSpread - Seamless 4:5 Instagram photo and video carousel skill" width="100%" />
</p>

<p align="center">
  <strong>Language:</strong>
  <a href="README.md">English</a> |
  <a href="docs/zh-TW/README.md">繁體中文</a>
</p>

<p align="center">
  <a href="SKILL.md"><img src="https://img.shields.io/badge/skill-swipespread-E07856?style=flat" alt="Skill swipespread" /></a>
  <img src="https://img.shields.io/badge/format-4%3A5%20(1080x1350)-181717" alt="4:5 1080x1350 format" />
  <img src="https://img.shields.io/badge/dependencies-zero-2ea44f" alt="Zero dependencies" />
</p>

<p align="center">
  <a href="https://github.com/ncusspm25/swipespread"><img src="https://img.shields.io/github/stars/ncusspm25/swipespread?style=flat" alt="GitHub stars" /></a>
  <a href="https://github.com/ncusspm25/swipespread/forks"><img src="https://img.shields.io/github/forks/ncusspm25/swipespread?style=flat" alt="GitHub forks" /></a>
  <a href="https://github.com/ncusspm25/swipespread/issues"><img src="https://img.shields.io/github/issues/ncusspm25/swipespread?style=flat" alt="GitHub issues" /></a>
  <a href="https://github.com/ncusspm25/swipespread/commits/main"><img src="https://img.shields.io/github/last-commit/ncusspm25/swipespread?style=flat" alt="Last commit" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/-Instagram%204%3A5-E4405F?logo=instagram&logoColor=white" alt="Instagram 4:5" />
  <img src="https://img.shields.io/badge/-Codex-10A37F" alt="Codex" />
  <img src="https://img.shields.io/badge/-Claude%20Code-D97757" alt="Claude Code" />
  <img src="https://img.shields.io/badge/-Antigravity-4285F4" alt="Antigravity" />
</p>

> [!WARNING]
> **Local media stays local — never uploaded automatically.** Install `swipespread` only from [github.com/ncusspm25/swipespread](https://github.com/ncusspm25/swipespread). Keep original user media, personal details, and project outputs out of shared skill repos, and upload carousel posts only when explicitly requested.

## Quick Links

<div align="center">

<table aria-label="SwipeSpread primary links">
<tr>
<td width="33%" align="center">
  <a href="#install-swipespread">
    <img src="assets/icons/install.svg" height="42" alt="Install SwipeSpread" /><br />
    <strong>Install Guide</strong>
  </a><br />
  <sub>Portable Markdown · Zero deps</sub>
</td>
<td width="33%" align="center">
  <a href="SKILL.md">
    <img src="assets/icons/architecture.svg" height="42" alt="Canvas Spec and Workflow" /><br />
    <strong>Canvas Spec &amp; QA</strong>
  </a><br />
  <sub>1080×1350 splits · Video &amp; stills</sub>
</td>
<td width="33%" align="center">
  <a href="docs/zh-TW/README.md">
    <img src="assets/icons/docs.svg" height="42" alt="Traditional Chinese Docs" /><br />
    <strong>繁體中文說明</strong>
  </a><br />
  <sub>安裝步驟 · 無縫跨頁規格 · 範例展示</sub>
</td>
</tr>
</table>

</div>

<sub>**Seamless 4:5 carousel storytelling.** Shared panorama canvas, lead-subject priority, trimmed video excerpts, and phone-scale QA.</sub>

<p align="center"><a href="#install-swipespread">Jump to install ↓</a></p>

# SwipeSpread

An agent skill for designing seamless **4:5 (`1080 × 1350`)** Instagram photo spreads, framed journals, and mixed photo/video carousels while preserving original framing. See [SKILL.md](SKILL.md) for the complete workflow.

```text
inspect local media -> confirm lead & seams -> compose 1080*N x 1350 canvas -> slice -> phone-scale QA
```

> Draw shared spreads on a continuous `1080 × page_count` canvas first — slice at exact `1080 px` intervals so panoramas flow cleanly across swipes.

## What It Can Do

| Capability | Behavior | Export / QA Spec |
| --- | --- | --- |
| **Choose a lead** | Places the stated lead on the cover and key moments; asks the user when several people could be the lead | Avoids placing joins across faces or focal details |
| **Shared cross-page joins** | Composes across a continuous `1080 × page_count` by `1350` px canvas before slicing | Preserves original framing & edges without covering neighbors |
| **Trim video for the carousel** | Selects requested time ranges or strong moments from longer clips inside the 4:5 frame | `648 × 1152` inner frame preserves 9:16 video; H.264 MP4 + AAC (`yuv420p`) |
| **Iterate & verify** | Exports a single sample page first on request; inspects numbered slides & stitched preview at phone scale | Delivers `01.jpg`, `02.jpg`, `03.mp4` cleanly outside preview folders |

## Example · Alpine Rail Notes

[![Four Instagram carousel pages. A Swiss mountain overlook opens the story, a red train beside an alpine lake spans the two middle pages, and Lake Sils closes the story.](examples/alpine-rail-notes/preview.jpg)](examples/alpine-rail-notes/preview.jpg)

Pages **02 and 03** share one photograph. The seam sits beyond the train so the track and lakeshore carry the eye from one slide into the next. The opening and closing photos keep their original framing inside warm white borders.

**Individual `1080 × 1350` slides:** [01 · Cover](examples/alpine-rail-notes/01.jpg) · [02 · Left](examples/alpine-rail-notes/02.jpg) · [03 · Right](examples/alpine-rail-notes/03.jpg) · [04 · Closing](examples/alpine-rail-notes/04.jpg)

## Install SwipeSpread

> [!IMPORTANT]
> Works in Codex, Claude Code, Antigravity, or any Agent Skills-compatible tool. Your agent uses local image/video inspection and rendering tools already available in its workspace.

**macOS / Linux:**

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/ncusspm25/swipespread.git "$HOME/.agents/skills/swipespread"
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills" | Out-Null
git clone https://github.com/ncusspm25/swipespread.git "$HOME\.agents\skills\swipespread"
```

<details>
<summary><strong>Usage prompt example &amp; export checklist</strong></summary>

```text
Use $swipespread with these photos and video clip to design a 5-page 4:5 Instagram carousel. Keep original framing and put the join between pages 2 and 3.
```

- All exported slides verify at exact `1080 × 1350`, decode cleanly, and use sRGB for stills.
- Video exports inspect start, cuts, and end frames (plus audio playback when available).
- Stitched `preview.jpg` stays outside the upload folder so it is never posted accidentally.

</details>

## What's Inside

```text
swipespread/
|-- assets/
|   |-- hero.png                          # Repository hero banner
|   |-- icons/                            # Quick-link SVG icons
|-- SKILL.md                              # Carousel planning, composition & QA workflow
|-- examples/alpine-rail-notes/           # Worked 4-page 1080x1350 example + stitched preview
|-- docs/zh-TW/README.md                  # Traditional Chinese README
```

## Photo Credits (Example)

- Engadin overlook by [Mike Dennler](https://unsplash.com/photos/forest-top-view-during-daytime-93KTLDGoFQw)
- Bernina Express by [Sara Groblechner](https://unsplash.com/photos/red-train-near-lake-D5aHNDl9jGA)
- Lake Sils by [Christopher Politano](https://unsplash.com/photos/lake-and-pine-forest-mountain-landscape-fguTSQeKvDE)

The example photos are used under the [Unsplash License](https://unsplash.com/license).

<p align="center">
  <img src="../../assets/hero.png" alt="SwipeSpread - 無縫 4:5 Instagram 照片與影片輪播貼文設計 Skill" width="100%" />
</p>

<p align="center">
  <strong>語言：</strong>
  <a href="../../README.md">English</a> |
  <a href="README.md">繁體中文</a>
</p>

<p align="center">
  <a href="../../SKILL.md"><img src="https://img.shields.io/badge/skill-swipespread-E07856?style=flat" alt="Skill swipespread" /></a>
  <img src="https://img.shields.io/badge/format-4%3A5%20(1080x1350)-181717" alt="4:5 1080x1350 格式" />
  <img src="https://img.shields.io/badge/dependencies-zero-2ea44f" alt="零依賴" />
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
> **本機素材不外流、絕不自動上傳貼文。** 請僅從 [github.com/ncusspm25/swipespread](https://github.com/ncusspm25/swipespread) 安裝 `swipespread`。所有原始照片、個人資訊與輸出結果皆留在本地專案中，僅在使用者明確要求時才會執行發布。

## 快速導覽

<div align="center">

<table aria-label="SwipeSpread 快速連結">
<tr>
<td width="33%" align="center">
  <a href="#安裝與使用">
    <img src="../../assets/icons/install.svg" height="42" alt="安裝與使用" /><br />
    <strong>安裝與使用</strong>
  </a><br />
  <sub>純 Markdown · 零外部依賴</sub>
</td>
<td width="33%" align="center">
  <a href="../../SKILL.md">
    <img src="../../assets/icons/architecture.svg" height="42" alt="畫布規格與驗收" /><br />
    <strong>畫布規格與驗收</strong>
  </a><br />
  <sub>1080×1350 切片 · 影音同步輸出</sub>
</td>
<td width="33%" align="center">
  <a href="../../README.md">
    <img src="../../assets/icons/docs.svg" height="42" alt="English README" /><br />
    <strong>English README</strong>
  </a><br />
  <sub>Full English documentation</sub>
</td>
</tr>
</table>

</div>

<sub>**無縫 4:5 Instagram 輪播排版工作流。** 共享全景畫布、主角優先取景、影片片段裁切與手機視角驗收。</sub>

<p align="center"><a href="#安裝與使用">直接跳至安裝 ↓</a></p>

# SwipeSpread

專為規劃、排版並匯出無縫 **4:5（`1080 × 1350`）** Instagram 照片跨頁、相框日誌與混排影音輪播貼文設計的 Agent Skill，完整保留原始照片構圖比例。完整流程見 [SKILL.md](../../SKILL.md)。

```text
檢視本機素材 -> 確認主角與跨頁接縫 -> 繪製 1080*N × 1350 共享畫布 -> 精確切片 -> 手機尺寸 QA
```

> 先在連續的 `1080 × 頁數` 寬畫布上排版，再以 `1080 px` 等距切片，讓滑動跨頁自然流暢。

## 核心能力

| 能力 | 處理方式 | 輸出與驗收規格 |
| --- | --- | --- |
| **指定主角** | 將指定主角排在封面與關鍵頁；若有多位可能人選會先向使用者確認 | 接縫避開人臉、文字與視覺焦點 |
| **無縫跨頁構圖** | 先在 `1080 × page_count` × `1350` 畫布排好跨頁圖與留白再切割 | 保留原圖邊緣不裁壞、鄰頁照片不互蓋 |
| **混排影片裁切** | 依指定時間段或挑選精華片段嵌入相同的 4:5 頁面 | 內框 `648 × 1152` 保留 9:16 比例；H.264 MP4 + AAC（`yuv420p`） |
| **單頁試樣與 QA** | 可先匯出單一試樣確認風格再批產；輸出以手機比例複檢邊界與轉場 | 依序輸出 `01.jpg`、`02.jpg`、`03.mp4`；拼接預覽另存資料夾外 |

## 範例 · Alpine Rail Notes

[![四頁 Instagram 輪播展示：瑞士山景俯瞰開場、紅色列車與高山湖泊橫跨中間兩頁跨頁、席爾斯湖收尾。](../../examples/alpine-rail-notes/preview.jpg)](../../examples/alpine-rail-notes/preview.jpg)

第 **02 與 03 頁**共享同一張寬幅照片，接縫巧妙避開紅色列車本身，讓鐵道與湖岸線順暢引導視線跨越滑動邊界；首尾兩頁則保留原始構圖並搭配暖白邊框。

**單頁 `1080 × 1350` 原圖：** [01 · 封面](../../examples/alpine-rail-notes/01.jpg) · [02 · 左跨頁](../../examples/alpine-rail-notes/02.jpg) · [03 · 右跨頁](../../examples/alpine-rail-notes/03.jpg) · [04 · 收尾](../../examples/alpine-rail-notes/04.jpg)

## 安裝與使用

> [!IMPORTANT]
> 適用於 Codex、Claude Code、Antigravity 等支援 Agent Skills 的環境。

**Windows PowerShell：**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills" | Out-Null
git clone https://github.com/ncusspm25/swipespread.git "$HOME\.agents\skills\swipespread"
```

**macOS / Linux：**

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/ncusspm25/swipespread.git "$HOME/.agents/skills/swipespread"
```

## 範例照片授權致謝

- Engadin overlook：[Mike Dennler](https://unsplash.com/photos/forest-top-view-during-daytime-93KTLDGoFQw)
- Bernina Express：[Sara Groblechner](https://unsplash.com/photos/red-train-near-lake-D5aHNDl9jGA)
- Lake Sils：[Christopher Politano](https://unsplash.com/photos/lake-and-pine-forest-mountain-landscape-fguTSQeKvDE)

範例照片依 [Unsplash License](https://unsplash.com/license) 使用。

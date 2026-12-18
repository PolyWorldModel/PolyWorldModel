<p align="center"><img src="brand/avatar.png" width="80" height="80" alt="PolyWorldModel"></p>

<h1 align="center">PolyWorldModel</h1>

<p align="center"><strong>讓 AI 在世界模型中推演不同選擇的後果，再決定如何在真實世界中行動。</strong></p>

<p align="center"><strong><a href="https://polyworldmodel.pages.dev/">進入校園 ↗</a></strong> &nbsp;·&nbsp; <a href="media/preview.mp4">觀看短片 · 30 秒</a></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <strong>繁體中文</strong> &nbsp;·&nbsp; <a href="README.zh-Hans.md">简体中文</a> &nbsp;·&nbsp; <a href="README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="README.ko.md">한국어</a></p>

<p align="center">
  <strong><a href="https://discord.gg/3MFVmUaV7B">加入 Discord</a></strong> &nbsp;·&nbsp; <a href="https://github.com/PolyWorldModel/PolyWorldModel/issues">GitHub Issues</a> &nbsp;·&nbsp; <a href="mailto:polyworldmodel@163.com">聯絡團隊</a>
</p>

<p align="center"><a href="https://polyworldmodel.pages.dev/"><img src="docs/university-square.jpg" width="100%" alt="大學廣場 · 開發版 AI 增強全景"></a></p>

## Vision｜研究願景

我們希望構建一個能夠理解物理空間、預測環境演化、推演行動後果的世界模型。

從一所大學的校園開始，讓人工智能在進入真實世界之前，先理解它、探索它，並學習如何與之互動。我們首個研究場景是香港理工大學紅磡校園。

## Motivation｜研究動機

- 如果所有人都遵循同一項避開擠塞的建議，原本最暢通的路線還會暢通嗎？
- 如果一千台機械人同時進入校園，現有的交通系統還能正常運作嗎？
- 如果改動一座建築物的出入口，整個校園的人流分布會如何改變？

在真實世界中驗證這些假設，往往成本高昂，也可能干擾人們的日常活動。

## Research｜研究問題

| 研究方向 | 核心問題 |
| --- | --- |
| **World Representation** | 如何構建統一描述物理空間、語義關係和動態實體的世界表示？ |
| **World Dynamics** | 如何預測不同主體採取行動後，環境及其他主體的狀態演化？ |
| **Counterfactual Reasoning** | 如何在相同初始條件下推演不同決策的長期後果？ |

## Methodology｜研究方法

我們計劃訓練一個以行動為條件的世界模型。給定當前世界狀態 $s_t$ 和智能體的行動 $a_t$，模型預測下一刻的世界狀態。

$$
\hat{s}_{t+1} = f_\theta(s_t, a_t)
$$

從同一個初始狀態出發，分別輸入不同的行動序列，逐步推演未來，就能比較不同決策可能產生的長期後果。

**目前實現**　[三維重建](https://polyworldmodel.pages.dev/?tour=1)負責空間表示和視覺化。[午餐分流](https://polyworldmodel.pages.dev/?lunch=1)採用模擬數據，[機械人讓行](https://polyworldmodel.pages.dev/?robot=1)由預設規則驅動。

**下一步**　學習環境和其他主體如何回應行動，再以實際觀測驗證模型對後續狀態的預測。

## Research Roadmap｜研究路線

| 階段 | 研究方向 | 目標 |
| --- | --- | --- |
| I | Spatial Reconstruction | 真實物理空間重建 |
| II | Dynamic World Modeling | 動態環境建模與預測 |
| III | Counterfactual Simulation | 多智能體互動與反事實推演 |
| IV | Embodied Intelligence | 具身智能訓練與現實遷移 |

校園是起點。我們希望把這套方法從校園拓展至港鐵站、機場、醫院和工業園區，最終延伸至城市。

> **PolyWorldModel 的長遠目標，是讓每一個真實物理空間，都擁有一個可以被人工智能理解、預測和反覆試驗的平行世界。**

## 聯絡我們

**PolyWorldModel Team**<br>
[polyworldmodel@163.com](mailto:polyworldmodel@163.com)

獨立研究項目，並非校方出品。

<details>
<summary>數據與素材致謝</summary>

- **人物模型** — “Old Man” by [Bake3D](https://bake3d.ai/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · 角色經姿勢調整後渲染成片
- **空間數據** — 3D Visualisation Map © The Government of the Hong Kong Special Administrative Region · [Lands Department](https://3d.map.gov.hk/)

</details>

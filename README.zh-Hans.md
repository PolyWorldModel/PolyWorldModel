<p align="center"><img src="brand/avatar.png" width="80" height="80" alt="PolyWorldModel"></p>

<h1 align="center">PolyWorldModel</h1>

<p align="center"><strong>让 AI 在世界模型中推演不同选择的后果，再决定如何在真实世界中行动。</strong></p>

<p align="center"><strong><a href="https://polyworldmodel.pages.dev/">进入校园 ↗</a></strong> &nbsp;·&nbsp; <a href="media/preview.mp4">观看短片 · 30 秒</a></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <strong>简体中文</strong> &nbsp;·&nbsp; <a href="README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="README.ko.md">한국어</a></p>

<p align="center">
  <strong><a href="https://discord.gg/3MFVmUaV7B">加入 Discord</a></strong> &nbsp;·&nbsp; <a href="https://github.com/PolyWorldModel/PolyWorldModel/issues">GitHub Issues</a> &nbsp;·&nbsp; <a href="mailto:polyworldmodel@163.com">联系团队</a>
</p>

<p align="center"><a href="https://polyworldmodel.pages.dev/"><img src="docs/university-square.jpg" width="100%" alt="大学广场 · 开发版 AI 增强全景"></a></p>

## Vision｜研究愿景

我们希望构建一个能够理解物理空间、预测环境演化、推演行动后果的世界模型。

从一座大学校园开始，让人工智能能够在进入真实世界之前，理解它、探索它，并学习如何与之交互。我们的首个研究场景是香港理工大学红磡校园。

## Motivation｜研究动机

- 如果所有人都遵循同一条避堵建议，原本最畅通的路线还会畅通吗？
- 如果一千台机器人同时进入校园，现有的交通系统还能正常运转吗？
- 如果改变一座建筑的出入口，整个校园的人流分布将如何变化？

在真实世界中验证这些假设，往往意味着高昂的成本，以及对正常社会活动的干扰。

## Research｜研究问题

| 研究方向 | 核心问题 |
| --- | --- |
| **World Representation** | 如何构建统一描述物理空间、语义关系和动态实体的世界表示？ |
| **World Dynamics** | 如何预测不同主体采取行动后，环境及其他主体的状态演化？ |
| **Counterfactual Reasoning** | 如何在相同初始条件下推演不同决策的长期后果？ |

## Methodology｜研究方法

我们计划训练一个以行动为条件的世界模型。给定当前世界状态 $s_t$ 和智能体的行动 $a_t$，模型预测下一时刻的世界状态。

$$
\hat{s}_{t+1} = f_\theta(s_t, a_t)
$$

从同一个初始状态出发，分别输入不同的行动序列，逐步推演未来，就能比较不同决策可能产生的长期后果。

**当前实现**　[三维重建](https://polyworldmodel.pages.dev/?tour=1)承担空间表示和可视化。[午餐分流](https://polyworldmodel.pages.dev/?lunch=1)使用模拟数据，[机器人让行](https://polyworldmodel.pages.dev/?robot=1)由预设规则驱动。

**下一步**　学习环境和其他主体如何响应行动，并用实际观测检验模型对后续状态的预测。

## Research Roadmap｜研究路线

| 阶段 | 研究方向 | 目标 |
| --- | --- | --- |
| I | Spatial Reconstruction | 真实物理空间重建 |
| II | Dynamic World Modeling | 动态环境建模与预测 |
| III | Counterfactual Simulation | 多智能体交互与反事实推演 |
| IV | Embodied Intelligence | 具身智能训练与现实迁移 |

校园是起点。我们希望把这套方法从校园拓展到地铁站、机场、医院和工业园区，最终延伸至城市。

> **PolyWorldModel 的长期目标，是让每一个真实物理空间，都拥有一个可以被人工智能理解、预测和反复试验的平行世界。**

## 联系我们

**PolyWorldModel Team**<br>
[polyworldmodel@163.com](mailto:polyworldmodel@163.com)

独立研究项目，非校方出品。

<details>
<summary>数据与素材致谢</summary>

- **人物模型** — “Old Man” by [Bake3D](https://bake3d.ai/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · 角色经姿势调整后渲染成片
- **空间数据** — 3D Visualisation Map © The Government of the Hong Kong Special Administrative Region · [Lands Department](https://3d.map.gov.hk/)

</details>

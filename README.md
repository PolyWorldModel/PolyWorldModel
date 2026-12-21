<p align="center"><img src="brand/avatar.png" width="80" height="80" alt="PolyWorldModel"></p>

<h1 align="center">PolyWorldModel</h1>

<p align="center"><strong>Let AI explore the consequences of different choices in a world model before acting in the real world.</strong></p>

<p align="center"><strong><a href="https://polyworldmodel.pages.dev/">Enter the campus ↗</a></strong> &nbsp;·&nbsp; <a href="media/preview.mp4">Watch the film · 30s.</a></p>

<p align="center"><strong>English</strong> &nbsp;·&nbsp; <a href="README.zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="README.zh-Hans.md">简体中文</a> &nbsp;·&nbsp; <a href="README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="README.ko.md">한국어</a></p>

<p align="center">
  <strong><a href="https://discord.gg/3MFVmUaV7B">Join Discord</a></strong> &nbsp;·&nbsp; <a href="https://github.com/PolyWorldModel/PolyWorldModel/issues">GitHub Issues</a> &nbsp;·&nbsp; <a href="mailto:polyworldmodel@163.com">Email the team</a>
</p>

<p align="center"><a href="https://polyworldmodel.pages.dev/"><img src="docs/university-square.jpg" width="100%" alt="University Square · AI-enhanced panorama from the development build"></a></p>

## Vision

We aim to build a world model that understands physical spaces, predicts how they change, and lets AI reason about the consequences of its actions.

We start at the Hung Hom campus of The Hong Kong Polytechnic University. Our goal is for AI to explore a place and learn how to interact with it before acting there in the physical world.

## Motivation

- If everyone follows the same advice to avoid congestion, will the fastest route still be the fastest?
- If a thousand robots enter the campus at once, can the existing transport network handle them?
- If we move the entrance to one building, how will pedestrian flows change across campus?

Testing these scenarios in the real world can be costly and disruptive to the people who use the space.

## Research

| Research area | Question |
| --- | --- |
| **World Representation** | How can a single representation capture physical space, semantic relationships, and moving entities? |
| **World Dynamics** | When agents act, how will the environment and other agents respond? |
| **Counterfactual Reasoning** | Starting from the same conditions, how can we compare the long-term consequences of different decisions? |

## Methodology

We aim to learn an action-conditioned world model. Given the current state $s_t$ and an agent’s action $a_t$, the model predicts the next state.

$$
\hat{s}_{t+1} = f_\theta(s_t, a_t)
$$

We can then start from the same state, roll out different sequences of actions, and compare how their consequences unfold over time.

**Current implementation**

The [3D reconstruction](https://polyworldmodel.pages.dev/?tour=1) represents and visualizes the campus. The [lunch planner](https://polyworldmodel.pages.dev/?lunch=1) uses simulated data, and the [robot crossing](https://polyworldmodel.pages.dev/?robot=1) follows a scripted yielding rule.

**Next step**

Learn how the environment and other agents respond to actions, then test the predicted states against observations.

## Research Roadmap

| Phase | Research area | Objective |
| --- | --- | --- |
| I | Spatial Reconstruction | Reconstruct real physical spaces. |
| II | Dynamic World Modeling | Learn and predict how environments evolve. |
| III | Counterfactual Simulation | Compare alternative decisions in multi-agent interactions. |
| IV | Embodied Intelligence | Train embodied agents and transfer their skills to the physical world. |

The campus is our starting point. We aim to extend this approach to transit stations, airports, hospitals, industrial parks, and eventually cities.

> **Our long-term goal is a parallel world for every physical space, where AI can understand its surroundings, predict what will happen, and test alternatives repeatedly.**

## Contact Us

**PolyWorldModel Team**<br>
[polyworldmodel@163.com](mailto:polyworldmodel@163.com)

An independent research project, unaffiliated with the university.

<details>
<summary>Data and asset credits</summary>

- **Character model** — “Old Man” by [Bake3D](https://bake3d.ai/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · posed and rendered for this film
- **Spatial data** — 3D Visualisation Map © The Government of the Hong Kong Special Administrative Region · [Lands Department](https://3d.map.gov.hk/)

</details>

## License

This repository is licensed under `ApacheNC-1.0`, an Apache-style source-available license that grants rights to everyone except Anthropic, PBC and its defined affiliates and systems. It is not the Apache License 2.0 and is not an OSI-approved Open Source license.

[![License: ApacheNC-1.0](https://img.shields.io/badge/License-ApacheNC--1.0-red.svg)](https://github.com/PolyWorldModel/apache-no-claude/blob/main/LICENSE)


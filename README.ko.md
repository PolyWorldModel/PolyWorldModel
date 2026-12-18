<p align="center"><img src="brand/avatar.png" width="80" height="80" alt="PolyWorldModel"></p>

<h1 align="center">PolyWorldModel</h1>

<p align="center"><strong>AI가 월드 모델에서 각 선택이 가져올 결과를 미리 살펴본 뒤 현실 세계에서 어떻게 행동할지 결정하도록 합니다.</strong></p>

<p align="center"><strong><a href="https://polyworldmodel.pages.dev/">캠퍼스 입장 ↗</a></strong> &nbsp;·&nbsp; <a href="media/preview.mp4">영상 보기 · 30초</a></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="README.zh-Hans.md">简体中文</a> &nbsp;·&nbsp; <a href="README.ja.md">日本語</a> &nbsp;·&nbsp; <strong>한국어</strong></p>

<p align="center">
  <strong><a href="https://discord.gg/3MFVmUaV7B">Discord 참여</a></strong> &nbsp;·&nbsp; <a href="https://github.com/PolyWorldModel/PolyWorldModel/issues">GitHub Issues</a> &nbsp;·&nbsp; <a href="mailto:polyworldmodel@163.com">이메일 문의</a>
</p>

<p align="center"><a href="https://polyworldmodel.pages.dev/"><img src="docs/university-square.jpg" width="100%" alt="대학 광장 · 개발 버전의 AI 보정 파노라마"></a></p>

## Vision｜연구 비전

물리적 공간을 이해하고 환경의 변화를 예측하며 행동의 결과를 추론하는 세계 모델을 구축하는 것이 목표입니다.

첫 연구 대상은 홍콩이공대학교 훙함 캠퍼스입니다. AI가 실제 공간에서 행동하기 전에 모델 안에서 그 공간을 탐색하고 주변 환경과 상호작용하는 방법을 배울 수 있도록 합니다.

## Motivation｜연구 동기

- 모든 사람이 같은 우회 경로를 추천받고 그대로 따라간다면 원래 가장 한산했던 길이 여전히 한산할까요?
- 로봇 천 대가 동시에 캠퍼스에 들어와도 기존 교통 체계가 정상적으로 작동할까요?
- 건물 하나의 출입구를 옮기면 캠퍼스 전체의 보행 흐름이 어떻게 달라질까요?

현실에서 이런 가설을 검증하려면 많은 비용이 들고 공간을 이용하는 사람들의 일상에도 영향을 줄 수 있습니다.

## Research｜연구 질문

| 연구 분야 | 핵심 질문 |
| --- | --- |
| **World Representation** | 물리적 공간, 의미 관계, 움직이는 개체를 하나의 세계 표현으로 어떻게 통합할 수 있을까? |
| **World Dynamics** | 한 주체가 행동했을 때 환경과 다른 주체의 상태가 어떻게 달라질지 예측할 수 있을까? |
| **Counterfactual Reasoning** | 동일한 초기 조건에서 서로 다른 결정의 장기적 결과를 어떻게 비교할 수 있을까? |

## Methodology｜연구 방법

행동을 조건으로 다음 상태를 예측하는 세계 모델을 학습하는 것이 목표입니다. 모델은 현재 세계의 상태 $s_t$ 와 에이전트의 행동 $a_t$ 를 입력받아 다음 시점의 상태를 예측합니다.

$$
\hat{s}_{t+1} = f_\theta(s_t, a_t)
$$

같은 초기 상태에서 서로 다른 행동을 순차적으로 입력하고 예측을 반복하면 각 결정이 장기적으로 어떤 결과를 가져오는지 비교할 수 있습니다.

**현재 구현**　[3차원 재구성](https://polyworldmodel.pages.dev/?tour=1)으로 공간을 표현하고 시각화합니다. [점심시간 혼잡 분산](https://polyworldmodel.pages.dev/?lunch=1)에는 모의 데이터를 사용하며 [로봇의 보행자 양보 행동](https://polyworldmodel.pages.dev/?robot=1)은 미리 정한 규칙을 따릅니다.

**다음 단계**　행동에 따라 환경과 다른 주체가 어떻게 반응하는지 학습하고 예측한 상태를 실제 관측 결과와 비교합니다.

## Research Roadmap｜연구 로드맵

| 단계 | 연구 분야 | 목표 |
| --- | --- | --- |
| I | Spatial Reconstruction | 실제 물리 공간 재구성 |
| II | Dynamic World Modeling | 동적 환경 모델링 및 예측 |
| III | Counterfactual Simulation | 다중 에이전트 상호작용 및 반사실적 추론 |
| IV | Embodied Intelligence | 체화 지능 훈련 및 실제 환경으로의 전이 |

캠퍼스에서 시작해 지하철역, 공항, 병원, 산업 단지로 연구 범위를 넓히고 궁극적으로 도시 전체에 적용하고자 합니다.

> **PolyWorldModel의 장기 목표는 모든 물리적 공간에 AI가 환경을 이해하고 미래를 예측하며 반복해서 실험할 수 있는 평행 세계를 만드는 것입니다.**

## 문의

**PolyWorldModel Team**<br>
[polyworldmodel@163.com](mailto:polyworldmodel@163.com)

대학에서 제작하지 않은 독립 연구 프로젝트입니다.

<details>
<summary>데이터 및 제작 기여자</summary>

- **인물 모델** — “Old Man” by [Bake3D](https://bake3d.ai/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · 영상에 맞춰 자세를 조정하고 렌더링함
- **공간 데이터** — 3D Visualisation Map © The Government of the Hong Kong Special Administrative Region · [Lands Department](https://3d.map.gov.hk/)

</details>

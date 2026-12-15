<p align="center"><img src="brand/avatar.png" width="80" height="80" alt="PolyWorldModel"></p>

<h1 align="center">PolyWorldModel</h1>

<p align="center"><strong>AI が世界モデルの中でさまざまな選択の結果を予測し、その上で現実世界でどう行動するかを決められるようにする。</strong></p>

<p align="center"><strong><a href="https://polyworldmodel.pages.dev/">キャンパスに入る ↗</a></strong> &nbsp;·&nbsp; <a href="media/preview.mp4">映像を見る · 30秒</a></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <a href="README.zh-Hans.md">简体中文</a> &nbsp;·&nbsp; <strong>日本語</strong> &nbsp;·&nbsp; <a href="README.ko.md">한국어</a></p>

<p align="center">
  <strong>WeChat 交流グループに参加</strong><br>
  <a href="docs/wechat-group.jpg"><img src="docs/wechat-group.jpg" width="280" alt="PolyWorldModel の WeChat グループ用 QR コード"></a><br>
  期限切れの場合は<a href="mailto:polyworldmodel@163.com">メールでご連絡ください</a>。
</p>

<p align="center"><a href="https://polyworldmodel.pages.dev/"><img src="docs/university-square.jpg" width="100%" alt="大学広場 · 開発版の AI 補正パノラマ"></a></p>

## Vision｜研究ビジョン

私たちは、物理空間を理解し、環境の変化を予測し、行動がもたらす結果を推論できる世界モデルの構築を目指しています。

最初の研究対象は香港理工大学の紅磡キャンパスです。AI が現実の空間で行動する前に、モデルの中でその場所を探索し、環境との関わり方を学べるようにします。

## Motivation｜研究の動機

- 全員が同じ混雑回避の提案に従ったら、最も空いていた経路はその後も空いているでしょうか。
- 千台のロボットが一斉にキャンパスに入ったら、現在の交通網は機能し続けるでしょうか。
- 建物の出入口を移したら、キャンパス全体の人の流れはどう変わるでしょうか。

現実の空間でこうした仮説を検証するには多くの費用がかかり、そこを利用する人々の日常生活にも影響が及びます。

## Research｜研究課題

| 研究領域 | 問い |
| --- | --- |
| **World Representation** | 物理空間、意味的な関係、動く主体をどのように統一的に表現できるか。 |
| **World Dynamics** | ある主体が行動したとき、環境や他の主体の状態がどう変化するかを予測できるか。 |
| **Counterfactual Reasoning** | 同じ初期条件から異なる意思決定がもたらす長期的な結果をどう比較できるか。 |

## Methodology｜研究手法

私たちは、行動を条件とする世界モデルの学習を目指しています。現在の世界の状態 $s_t$ とエージェントの行動 $a_t$ から、次の時点の状態を予測します。

$$
\hat{s}_{t+1} = f_\theta(s_t, a_t)
$$

同じ初期状態から異なる行動系列を与えて予測を繰り返し、意思決定の違いが長期的にどのような結果をもたらすかを比較します。

**現在の実装**　[3D 再構成](https://polyworldmodel.pages.dev/?tour=1)で空間を表現し、可視化しています。[昼食時の混雑分散](https://polyworldmodel.pages.dev/?lunch=1)には模擬データを用い、[ロボットの歩行者への譲り動作](https://polyworldmodel.pages.dev/?robot=1)は事前に定めたルールで制御しています。

**次の段階**　行動に対する環境や他の主体の反応を学習し、予測した状態を実際の観測結果と照合します。

## Research Roadmap｜研究ロードマップ

| 段階 | 研究領域 | 目標 |
| --- | --- | --- |
| I | Spatial Reconstruction | 実空間の再構成 |
| II | Dynamic World Modeling | 動的環境のモデル化と予測 |
| III | Counterfactual Simulation | 複数のエージェントの相互作用と反実仮想の検証 |
| IV | Embodied Intelligence | 身体性を持つ AI の訓練と実世界への転移 |

キャンパスを起点に、鉄道駅、空港、病院、工業団地、そして都市全体へと研究を広げていきます。

> **PolyWorldModel の長期目標は、あらゆる実空間に、AI が環境を理解し、未来を予測し、繰り返し試行できる並行世界をつくることです。**

## お問い合わせ

**PolyWorldModel Team**<br>
[polyworldmodel@163.com](mailto:polyworldmodel@163.com)

独立した研究プロジェクトです。大学の公式制作物ではありません。

<details>
<summary>データと素材のクレジット</summary>

- **人物モデル** — “Old Man” by [Bake3D](https://bake3d.ai/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · 映像用にポーズを調整してレンダリング
- **空間データ** — 3D Visualisation Map © The Government of the Hong Kong Special Administrative Region · [Lands Department](https://3d.map.gov.hk/)

</details>

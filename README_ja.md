**[English Version (英語) README.md](./README.md)**
# Cn-Slit-Scattering-Visualizer
* **Author / 著者:** Moriaki Mizuno (`MU-300`)
* **Framework / 体系:** Principal Ideal Cosmology (単項イデアル宇宙論)
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
* **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。
## Scope & Axiomatic Boundaries / 適用範囲および公理的境界
> **Axiomatic Foundation / 公理的基盤:**  
> This repository operates strictly within the metric-free framework of **Principal Ideal Cosmology**, anchored by the dual Zero Seat ($P_1 + P_2 + 0 = 1 + 0$, $P_1 P_2 = 0$) and discrete cyclic frame rates Cn. See [Scope & Axiomatic Boundaries (0. Axiom of the Zero Seat)](https://github.com/MU-300/MU-300/blob/main/README.md) for full definitions.  
> 本リポジトリは、計量を排した「**Principal Ideal Cosmology**」の体系（ゼロ座の二重性 $P_1 + P_2 + 0 = 1 + 0, \; P_1 P_2 = 0$ および離散フレームレート $C_n$）に基づいています。定義の詳細は親ドキュメントの [Scope 0項（ゼロ座の公理）](https://github.com/MU-300/MU-300/blob/main/README.md)/README.md)) を参照してください。
### 1. Axiom of Dimensionlessness & Metric-Free Formulation (無次元性および計量排除の公理)
All algebraic operations in this framework—specifically cyclic frame-rate rotation ( $C_n$) and orthogonal projection ( $` P_1 + P_2 = 1, \; P_1 P_2 = 0`$)—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.
本体系におけるすべての代数的演算――すなわち基本フレームレート Cn における離散回転および直交射影（$` P_1 + P_2 = 1, \; P_1 P_2 = 0`$ ）――は、 **物理単位や連続時空の計量を一切排除した純粋な無次元構造** の上で厳密に定義される。メートル、秒、キログラム、ジュールなどの外部計量単位や経験的な次元付き物理定数は本公理系に含まれない。

### 2. Post-Hoc Nature of Physical Scales (物理的スケールの事後性)
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly **out of scope**.
長さ・時間・質量・エネルギーなどの次元を持つ物理量は、本モデルの公理でも導出対象でもない。物理的スケールとは、観測者が外部の参照基準（ものさし）を導入した際に事後的に貼り付けられる解釈ラベルにすぎない。したがって、次元付き実験値への定量的フィッティングは本体系の **適用範囲外（Out of Scope）** とする。

### 3. Criteria for Structural & Topological Evaluation (構造的・トポロジカルな検証基準)
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
本体系の正当性は、連続計量値の近似精度ではなく、スケールを超えて保存される以下の離散代数的整合性と構造的不変量のみによって評価される：
* **Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ( $`P_1`$) condensation ratios, and root-system partitions.
  （**対称性の凝縮と縮退：** 許容される分岐数、単項イデアル $`P_1`$ への回収比率、およびルート系の分割構造）
* **Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $`P_2 `$ and discrete interference/cancellation patterns under $` C_n`$ sampling.
  （**直交アポトーシスと位相相殺：** 余剰自由度の $`P_2 `$ への排出条件、および $` C_n`$ サンプリング下における離散干渉・相殺パターン）
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.
  （**階層間同型性：** 次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）

---
**単項イデアル宇宙論（Principal Ideal Cosmology）** に基づき、**離散巡回フレームレート（Cₙ）** と **直交射影（P₁ + P₂ = 1）** のもとで **単スリット（ひとつ穴）の散乱・回折** および **2ノード CHSH / ベル不等式の相関** がどのように立ち上がるかをブラウザ上で動的に確認する、スタンドアロン HTML5 Canvas 可視化リポジトリです。

## インタラクティブ可視化ツール

いずれも外部ライブラリ不要の単一HTMLファイルで、PC・タブレットのブラウザでそのまま動作します（日英表示切替付き）。

| ファイル名 | 構造 | 確認できる内容 |
| :--- | :--- | :--- |
| **`cn_single_slit_visualizer.html`** | **1ノード（空間側）** | [▶ ブラウザで開く](https://mu-300.github.io/Cn-Slit-Scattering-Visualizer/cn_single_slit_visualizer.html) ／ 単スリット散乱の C₈ → C₁₆ → C₆₄ 動的蓄積シミュレーション。n を上げるにつれて離散的な段差が滑らかな sinc² 型の回折プロファイルへ収束する様子。 |
| **`cn_chsh_bell_visualizer.html`** | **2ノード（相関側）** | [▶ ブラウザで開く](https://mu-300.github.io/Cn-Slit-Scattering-Visualizer/cn_chsh_bell_visualizer.html) ／ 相関 E(θ) と CHSH 値 S(θ) の同期グラフ。古典／1ノード上限 **S = 2.0** と量子上限 **S = 2√2 ≈ 2.828** の基準線を明示し、位相コヒーレンスが生きている破れ領域（S > 2）を可視化。 |
> **補足（`C₈` の段差について）：** 本ツールで `C₈` や `C₁₆` の粗い段差やピーク低下をあえて表示しているのは、「現実の物理実験でその段差がそのまま観測できる」という主張ではありません。現実の実験装置が捉えているのは、高ギア比で細分化された極限（`C₆₄` 以上）に相当する滑らかな出力であり、本ツールでは**有限な離散フレームがいかにして滑らかな連続曲線（`sinc²` や `S = 2√2`）へ収束するかの過程**を視覚的に確認できます。

## 従来の波動光学との比較

| 比較項目 | 従来の波動光学 / 回折積分 / FDTD | 本手法（Cₙ 離散フレーム・直交射影） |
| :--- | :--- | :--- |
| **基本前提** | 連続な時空と計量（距離・波長 λ・時間刻み Δt）を必須とする | **計量なし。** 離散巡回フレーム Cₙ の引き継ぎ（θₖ₊₁ = θₖ + δₖ）のみ |
| **計算の中身** | 波動方程式の時間発展や連続的な回折積分（フーリエ変換など）を計算 | 各離散位相 φ で変調されたプロファイルを累積平均（Phase-Averaged Profile） |
| **空間位置の扱い** | 計算精度のために細かい固定グリッドに分割 | ステップ幅 δ = 2π / n に応じた解像度で観測窓に丸め込み（離散サンプリング） |
| **分解能の上げ方** | メッシュ幅と時間刻み Δt を小さくする（計算コスト増） | 巡回次数 n（C₈ → C₁₆ → C₆₄）を上げるだけで連続極限（sinc²）に収束 |
| **計算負荷・実行環境** | 高い（専用ライブラリや数値計算環境が一般的） | 極めて軽量（外部ライブラリ不要の単一HTMLでリアルタイム動作） |
| **主な検証ポイント** | 連続な実験曲線との厳密な数値一致 | 有限 n 特有の段差・モアレ揺らぎと連続極限への収束過程の可視化 |

> **手法の違い：** 従来の実験・理論のように「連続的な空間と角度 θ を外からスイープする」のではなく、**離散フレームの引き継ぎ（θₖ₊₁ = θₖ + δₖ, δₖ = 2π / n）** だけから干渉縞と S = 2√2 への収束が導かれる点を視覚化しています。

## Cₙ で粒子の散乱をシミュレーションする方法

本シミュレーターでは、連続的な時空上で粒子の軌跡を積分したり波動方程式を解いたりするのではなく、以下の4つの離散ステップで散乱・相関パターンを生成しています。

1. **巡回位相の引き継ぎ（Cₙ）：** 1周の位相サイクルを n 個の離散フレームに分割し、一定の角度ステップ δₖ = 2π / n で θₖ₊₁ = θₖ + δₖ と1コマずつ進めます（C₈ は 45.0°、C₁₆ は 22.5°、C₆₄ は 5.625°）。
2. **ステップ幅に応じた丸め込み（1ノード）：** 各離散位相 φ ごとに、ステップ幅 δ = 2π / n に応じた間隔でスクリーン位置を丸め込み（離散サンプリング）、その位相で変調された単スリット回折（sinc² 型）の強度分布を計算します。
3. **位相平均と粒子ヒットの蓄積：** n 個の離散フレームを順番に回しながら、各フレームの分布を足し合わせて右側の **Phase-Averaged Profile** をリアルタイムに更新します。同時に、その時点の確率分布に従って個々の赤い点（粒子の着弾）をサンプリングし、左側の画面に残像として蓄積させます。
4. **2ノード CHSH 側での評価：** 2ノード側でも同様に、連続的な角度スイープの代わりに離散フレーム Cₙ の引き継ぎを使い、S = 2.0（1ノード／古典上限）と S = 2√2 ≈ 2.828（2ノード／量子上限）の基準線に対する相関 E(θ) と S(θ) を評価しています。

> **離散位相の決定論と「ランダムさ」の扱いについて**
> * **物理的・概念的な解釈：** 上位の非計量な巡回構造（Cₙ）自体は決定論的ですが、下側の観測窓（P₁）が 1 粒ずつ検出するタイミングとは**非同期**です。そのため、全体のプロファイル（平均像）は決まっていても、個別の着弾点は確率的な揺らぎとして現れます。
> * **プログラム実装上の扱い：** 左画面の赤い点（個別の着弾点）を視覚化するときのみ、その非同期なサンプリングを模して**疑似乱数**を用いています。右側の **Phase-Averaged Profile** や CHSH 側の E(θ)・S(θ) の曲線そのものには乱数要素は一切含まれていません。
> * **距離 L・波長 λ・スリット幅 a を要素に入れていない理由**
> 現実の実験で散乱の広がりを決める計量パラメータ（光源〜スリット間の距離 L、スリット幅 a、波長 λ）は、最終的には無次元の比率（位相のズレ幅）として回折パターンに効きます。本手法は非計量のモデルであるため、これらの計量を個別に持たず、**離散フレーム Cₙ のステップ幅 δ = 2π / n と観測窓への丸め込み比率** に集約しています。距離や波長は「射影後（P₁ 側）で物差しを当てたときのスケール」であり、散乱構造そのものを決める前提には含めていません。

## 射影降下の中での本シミュレーションの位置づけ

本リポジトリが扱う単スリット散乱および CHSH/ベル相関は、**E₈ → H₄ → D₄ → F₄** の射影降下アーキテクチャと **C₈ → C₆₄** のギア比（フレーム解像度）の視点と一本の線でつながっています。

* **上側（射影前・親ギア側）：** C₈（1ステップ 45.0°）のような粗い離散の歯車や、細分化が入る前の基本骨格（正600胞体 H₄ の回転など）がむき出しになっている側です。この段階では、まだ私たちが物理と呼ぶ「現象」は立ち上がっていません。
* **下側（射影降下後・我々の観測側）：** 直交射影（P₁ + P₂ = 1）を経て余剰な自由度が丸め込まれ、さらに高ギア比で細分化（C₆₄、1ステップ 5.625° 以上）された結果、**滑らかな連続曲線（sinc² の回折縞や S = 2√2 の相関）** として立ち上がってくる出力側です。
* **1ノードと2ノードの境界：** 単一の観測窓（1ノード／P₁ のみ）では空間側に単スリット回折、相関側に古典上限 **|S| ≤ 2** が対応します。2つの観測窓が P₁ + P₂ = 1 のもとで位相差を共有するとき（2ノード）、S は 2.0 を超える破れ領域（**2 < |S| ≤ 2√2**）に入ります。

> **重要な区別：** C₈ → C₆₄ は、ルート図形（D₄ や G₂ など）の種類（代数階層）が変わる話ではありません。同じ直交射影 **P₁ + P₂ = 1** の下での **フレーム解像度（ギア比）の変化** を表しています。

## 関連リポジトリ

* **[MU-300](https://github.com/MU-300)** — 単項イデアル宇宙論 総合ポータル
* **[Cn-Rotation-Root-Visualizer](https://github.com/MU-300/Cn-Rotation-Root-Visualizer)** — 計量なしの観測点（正600胞体 H₄ 上の D₄ トライアリティ畳み込み・G₂ 二重六角形切り出し）
* **[Non-Metric-Bell-and-Double-Slit](https://github.com/MU-300/Non-Metric-Bell-and-Double-Slit)** — 理論・白書リポジトリ

## ライセンス

本リポジトリは **CC0 1.0 Universal**（パブリックドメイン）で公開しています。

## お問い合わせについて

本リポジトリに関するご質問・ご意見・技術的な議論は、**GitHub Issues** をご利用ください。個人メールへのご質問や個別サポートはお断りしております。

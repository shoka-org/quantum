# 量子センシングと計量

<!-- MAGI -->
> この章の本文は AI（MAGI）が出典をもとに書いた初稿で、専門家の査読はまだ受けていません。誤りや古くなった記述は、出典を添えた Issue または Pull Request で指摘してください。

## この章で扱うこと

量子の性質を使うと、測定の精度をどこまで高められるのか。

量子状態は、外からのわずかな影響にも敏感に反応する。
量子計算では、この敏感さは雑音による誤りの原因となるが、測定に使えば、ごくわずかな磁場や重力、時間の変化を捉える強力な道具となる。
こうした量子の性質を使う計測を、**量子センシング**と呼ぶ[^degen2017]。
本章では、まず測定の精度の理論的な限界である標準量子限界とハイゼンベルク限界を説明する。
次に、代表的な量子センサーとして、原子時計、ダイヤモンド中の NV センターなどの固体スピン、原子干渉計、スクイーズド光を順に扱う。
最後に、量子の現象が、国際単位系（SI）の基礎そのものになっていることを説明する。

## 標準量子限界とハイゼンベルク限界

### 測定の繰り返しと精度

量子系を使って何かの量（たとえば磁場の強さ）を測るとき、一回の測定の結果は確率的である（第1章参照）。
そのため、測定を N 回繰り返して平均をとる。
互いに独立な N 個の粒子で測定すると、推定の誤差は `1/√N` に比例して小さくなる。
これは、硬貨を何度も投げて表の出る確率を推定するときと同じ統計の法則であり、この精度の限界を**標準量子限界**（standard quantum limit, SQL）と呼ぶ[^giovannetti2004]。

### ハイゼンベルク限界

N 個の粒子を互いに**量子もつれ**の状態にしておくと、原理的には、誤差を `1/N` に比例して小さくできる。
これを**ハイゼンベルク限界**と呼ぶ[^giovannetti2004][^giovannetti2011]。
粒子が多いほど、標準量子限界とハイゼンベルク限界の差は大きくなる。
たとえば N = 100 万のとき、誤差は標準量子限界の 1000 分の 1 にまで小さくなりうる。

### 現実の制約

ただし、もつれた状態は雑音に非常に弱く、雑音があると、ハイゼンベルク限界の利点の多くが失われることが知られている。
実際の量子センサーの多くは、もつれを使わず、量子状態の敏感さそのものと、測定の繰り返しを活かして高い感度を得ている。
デーゲンらは、量子センシングを、(1) 量子化されたエネルギー準位を使うもの、(2) 量子の重ね合わせ（コヒーレンス）を使うもの、(3) 量子もつれを使うもの、という三つの段階に整理している[^degen2017]。

## 原子時計

### 時間の基準

時間の単位である「秒」は、1967 年以来、セシウム 133 原子の二つのエネルギー準位の間の遷移に対応する電磁波の周波数（9,192,631,770 ヘルツ）によって定義されている[^bipm2019]。
原子のエネルギー準位は、量子力学によって決まり、どの原子でも同じであるため、普遍的な時間の基準になる。
**原子時計**は、この遷移の周波数に、電磁波の発振器の周波数を合わせることで、正確な時を刻む。

### 光格子時計

マイクロ波の代わりに、周波数が約 10 万倍高い光の遷移を使えば、時計の精度を大きく高められる。
香取秀俊は、多数の原子を、レーザー光で作った格子状のくぼみ（光格子）に閉じ込め、原子の遷移の周波数をずらさない特別な波長（魔法波長）を用いる**光格子時計**を提案し、実現した[^takamoto2005][^katori2011]。
光格子時計は、多数の原子を同時に測定できるため、高い安定性が得られる。
光原子時計の精度は 18 桁に達しており、宇宙の年齢の間に 1 秒もずれない程度の精度である[^ludlow2015]。

### 時計で測る重力

一般相対性理論によれば、重力の強い場所ほど時間はゆっくり進む。
光格子時計は非常に精密なので、高さがわずか 1 センチメートル違うだけで生じる時間の進み方の差も検出できる。
東京スカイツリーの展望台と地上に置いた光格子時計の比較では、高さ約 450 メートルの差による時間の進み方の違いが測定され、一般相対性理論の検証と、時計による標高の測定の可能性が示された[^takamoto2020]。
こうした精度の向上を受けて、秒の定義を、セシウムから光の遷移に変える「秒の再定義」が国際的に議論されている。

## NV センターなどの固体スピン

### NV センター

ダイヤモンドの結晶の中で、炭素原子の一つが窒素原子に置き換わり、その隣が空孔（原子の抜けた穴）になった欠陥を、**NV センター**（nitrogen-vacancy center）と呼ぶ[^doherty2013]。
NV センターは、電子のスピン（第1章参照）をもち、次のような性質がある。

- 室温でも、スピンの量子状態が比較的長く保たれる。
- レーザー光を当てると、スピンの状態に応じて蛍光の明るさが変わるため、スピンの状態を光で読み出せる。
- マイクロ波で、スピンの状態を操作できる。

### 何を測れるか

NV センターのスピンのエネルギー準位は、磁場、電場、温度、圧力によってわずかに変化する。
この変化を測定することで、NV センターを、ナノメートルの大きさの**磁場センサー**や温度センサーとして使える[^degen2017]。
NV センターは原子の大きさの欠陥なので、測りたい物体に非常に近づけることができ、空間的に細かい測定が可能である。

### 応用

NV センターの応用として、次のようなものが研究されている。

- **生体計測**: 細胞の中の温度や、神経の活動にともなう微弱な磁場の測定。
- **物質科学**: 磁性体や超伝導体の中の磁場の分布の、ナノメートルの分解能での観察。
- **小さな試料の核磁気共鳴**: ごく少量の試料に対する核磁気共鳴（NMR）の測定。

NV センターのほかにも、炭化ケイ素や窒化ホウ素の中の欠陥など、他の固体のスピンもセンサーとして研究されている。

## 原子干渉計

### 物質波の干渉

第1章で述べたように、原子のような物質も波の性質をもつ。
原子を、レーザー光によって二つの経路に分け、ふたたび重ね合わせると、光と同じように干渉が起こる。
これを**原子干渉計**と呼ぶ[^cronin2009]。
二つの経路で原子が感じる重力や加速度、回転がわずかに違うと、干渉の結果が変化するため、それらを精密に測定できる。

### 重力と回転の測定

カセビッチとチューは 1991 年、レーザー光で冷やした原子を使った原子干渉計で、重力加速度を測定した[^kasevich1991]。
原子干渉計を使った装置は、次のような用途に使われている。

| 装置 | 測るもの | 用途の例 |
| --- | --- | --- |
| 重力計 | 重力加速度 | 地下の資源や空洞の探査、火山の観測 |
| 重力勾配計 | 重力の場所による変化 | 地下構造の測定 |
| ジャイロスコープ | 回転 | 衛星測位（GPS など）に頼らない航法 |

### 基礎物理への応用

原子干渉計は、基礎物理の検証にも使われている。
重力定数の測定、重力と量子力学の関係の検証、暗黒物質の探索、重力波の検出などへの応用が研究されている[^cronin2009]。

## スクイーズド光

### 光の量子的な揺らぎ

光には、量子力学による避けられない揺らぎ（量子雑音）がある。
光の振幅と位相の揺らぎの間には、第1章で扱った不確定性関係と同じ形の関係があり、両方を同時にゼロにすることはできない。
しかし、一方の揺らぎを大きくする代わりに、もう一方の揺らぎを標準的な値より小さくすることはできる。
このように揺らぎを「押しつぶした」光を、**スクイーズド光**と呼ぶ。

### 重力波望遠鏡

ケイブスは 1981 年、干渉計の測定精度を制限する量子雑音を、スクイーズド光を入れることで減らせることを示した[^caves1981]。
この考え方は、重力波を検出するレーザー干渉計で実用化された。
2015 年に重力波を初めて直接検出した LIGO では、スクイーズド光を用いて、量子雑音による感度の限界を超えることがまず実証され[^aasi2013]、その後の観測で、スクイーズド光が感度の向上に使われている[^tse2019]。
重力波の検出に必要な精度は、数キロメートルの腕の長さの変化を、陽子の大きさの 1 万分の 1 程度の精度で測るものであり、量子雑音の制御が欠かせない。

## 量子と SI 単位

### 2019 年の SI の改定

2019 年、国際単位系（SI）が大きく改定され、7 つの基本単位のすべてが、自然界の定数（**定義定数**）の値を固定することで定義されるようになった[^bipm2019]。
たとえば、キログラムは、それまでの国際キログラム原器という「物」ではなく、プランク定数 h の値を固定することで定義されるようになった。
光の速さ c、電気素量 e、ボルツマン定数 k、アボガドロ定数なども、値が固定された。

### 量子現象による電気の単位の実現

この改定で重要な役割を果たしたのが、量子現象を使った電気の単位の実現である。

- **ジョセフソン効果**: 二つの超伝導体を薄い絶縁体で隔てた接合（ジョセフソン接合）にマイクロ波を当てると、周波数とプランク定数・電気素量だけで決まる、正確に量子化された電圧が現れる[^josephson1962]。これにより、電圧の標準が実現される。
- **量子ホール効果**: 低温・強磁場の中の二次元の電子系では、電気抵抗が、プランク定数と電気素量だけで決まる値 `h/e²` の整数分の一に量子化される[^klitzing1980]。これにより、抵抗の標準が実現される。

これらの量子現象は、物質の種類や形によらず、どこでも同じ値を与えるため、世界中で同じ単位を再現できる。
また、キログラムの新しい定義を実際の質量の測定に結びつける装置（キッブルバランス）でも、ジョセフソン効果と量子ホール効果が使われている。
量子力学は、測定の道具であるだけでなく、私たちが使う単位の基礎そのものになっている。

[^degen2017]: C. L. Degen, F. Reinhard, and P. Cappellaro, "Quantum Sensing," *Reviews of Modern Physics* 89 (2017): 035002, https://doi.org/10.1103/RevModPhys.89.035002.

[^giovannetti2004]: Vittorio Giovannetti, Seth Lloyd, and Lorenzo Maccone, "Quantum-Enhanced Measurements: Beating the Standard Quantum Limit," *Science* 306, no. 5700 (2004): 1330–1336, https://doi.org/10.1126/science.1104149.

[^giovannetti2011]: Vittorio Giovannetti, Seth Lloyd, and Lorenzo Maccone, "Advances in Quantum Metrology," *Nature Photonics* 5 (2011): 222–229, https://doi.org/10.1038/nphoton.2011.35.

[^bipm2019]: Bureau International des Poids et Mesures, *The International System of Units (SI)*, 9th ed. (Sèvres: BIPM, 2019), https://www.bipm.org/en/publications/si-brochure.

[^takamoto2005]: Masao Takamoto et al., "An Optical Lattice Clock," *Nature* 435 (2005): 321–324, https://doi.org/10.1038/nature03541.

[^katori2011]: Hidetoshi Katori, "Optical Lattice Clocks and Quantum Metrology," *Nature Photonics* 5 (2011): 203–210, https://doi.org/10.1038/nphoton.2011.45.

[^ludlow2015]: Andrew D. Ludlow et al., "Optical Atomic Clocks," *Reviews of Modern Physics* 87 (2015): 637–701, https://doi.org/10.1103/RevModPhys.87.637.

[^takamoto2020]: Masao Takamoto et al., "Test of General Relativity by a Pair of Transportable Optical Lattice Clocks," *Nature Photonics* 14 (2020): 411–415, https://doi.org/10.1038/s41566-020-0619-8.

[^doherty2013]: Marcus W. Doherty et al., "The Nitrogen-Vacancy Colour Centre in Diamond," *Physics Reports* 528, no. 1 (2013): 1–45, https://doi.org/10.1016/j.physrep.2013.02.001.

[^cronin2009]: Alexander D. Cronin, Jörg Schmiedmayer, and David E. Pritchard, "Optics and Interferometry with Atoms and Molecules," *Reviews of Modern Physics* 81 (2009): 1051–1129, https://doi.org/10.1103/RevModPhys.81.1051.

[^kasevich1991]: Mark Kasevich and Steven Chu, "Atomic Interferometry Using Stimulated Raman Transitions," *Physical Review Letters* 67 (1991): 181–184, https://doi.org/10.1103/PhysRevLett.67.181.

[^caves1981]: Carlton M. Caves, "Quantum-Mechanical Noise in an Interferometer," *Physical Review D* 23 (1981): 1693–1708, https://doi.org/10.1103/PhysRevD.23.1693.

[^aasi2013]: J. Aasi et al. (LIGO Scientific Collaboration), "Enhanced Sensitivity of the LIGO Gravitational Wave Detector by Using Squeezed States of Light," *Nature Photonics* 7 (2013): 613–619, https://doi.org/10.1038/nphoton.2013.177.

[^tse2019]: M. Tse et al., "Quantum-Enhanced Advanced LIGO Detectors in the Era of Gravitational-Wave Astronomy," *Physical Review Letters* 123 (2019): 231107, https://doi.org/10.1103/PhysRevLett.123.231107.

[^josephson1962]: B. D. Josephson, "Possible New Effects in Superconductive Tunnelling," *Physics Letters* 1, no. 7 (1962): 251–253, https://doi.org/10.1016/0031-9163(62)91369-0.

[^klitzing1980]: K. v. Klitzing, G. Dorda, and M. Pepper, "New Method for High-Accuracy Determination of the Fine-Structure Constant Based on Quantized Hall Resistance," *Physical Review Letters* 45 (1980): 494–497, https://doi.org/10.1103/PhysRevLett.45.494.
<!-- /MAGI -->

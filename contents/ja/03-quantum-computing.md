# 量子計算

<!-- MAGI -->
> この章の本文は AI（MAGI）が出典をもとに書いた初稿で、専門家の査読はまだ受けていません。誤りや古くなった記述は、出典を添えた Issue または Pull Request で指摘してください。

## この章で扱うこと

量子計算機は、どのような問題をどれだけ速く解けるのか。

量子計算機は、しばしば「あらゆる計算を飛躍的に速くする夢の計算機」として語られる。
しかし実際には、量子計算機が古典計算機より大幅に速く解けることが分かっている問題は限られている。
本章では、量子計算がどのような計算のモデルで表されるかを整理し、代表的な量子アルゴリズムであるショアのアルゴリズムとグローバーのアルゴリズム、量子計算の本命とされる量子シミュレーション、現在の不完全な量子計算機で試みられている変分アルゴリズムを順に扱う。
そのうえで、量子計算の能力と限界を理論的に扱う量子計算量理論を説明し、最後に、量子計算機が古典計算機を上回ったとする「量子優位性」の実験とその評価を取り上げる。

## 量子計算のモデル

### 量子回路モデル

最も標準的な量子計算のモデルは、第2章で扱った**量子回路モデル**である[^nielsen2010]。
量子ビットを初期化し、量子ゲートを順に作用させ、最後に測定する。
アルゴリズムの効率は、必要な量子ビットの数と、ゲートの数や回路の深さ（並列に実行できないゲートの段数）で測られる。

### 他のモデル

量子回路モデルのほかにも、次のような計算のモデルがある。
これらは計算能力の点では量子回路モデルと同等であることが示されているが、物理的な実装や、アルゴリズムの考え方が異なる。

| モデル | 考え方 | 主な関連する実装 |
| --- | --- | --- |
| 測定型量子計算 | 多数の量子ビットを大きくもつれた状態（クラスター状態）にしておき、一つずつ測定することで計算を進める | 光（第6章参照） |
| 断熱量子計算 | 解きやすい問題の基底状態から出発し、ハミルトニアンをゆっくり変えて、解きたい問題の基底状態に移す | 量子アニーリング |
| トポロジカル量子計算 | 特殊な粒子（エニオン）の入れ替えの仕方で計算を表し、局所的な雑音に強い計算をめざす | 研究段階[^kitaev2003] |

### 量子アニーリング

断熱量子計算の考え方を、組み合わせ最適化問題に応用したものが**量子アニーリング**である。
量子アニーリングの理論は、門脇正史と西森秀稔によって提案された[^kadowaki1998]。
量子アニーリングを行う専用の装置は商用化されているが、汎用の量子計算機ではなく、古典的な最適化手法に対してどれだけ優位があるかについては、議論が続いている。

## ショアのアルゴリズム

### 素因数分解

1994 年、ショアは、大きな整数の**素因数分解**と**離散対数問題**を、量子計算機で多項式時間で解くアルゴリズムを示した[^shor1997]。
大きな整数の素因数分解は、知られている最良の古典アルゴリズムでも、桁数に対して指数関数に近い時間がかかる。
この難しさは、インターネットの安全な通信を支える RSA 暗号の安全性の根拠となっている。
離散対数問題の難しさも、楕円曲線暗号などの安全性の根拠である。
ショアのアルゴリズムは、量子計算機が実用的に重要な問題で古典計算機を指数関数的に上回りうることを示し、量子計算の研究を一気に加速させた（第8章参照）。

### 周期の発見に帰着させる

ショアのアルゴリズムの要点は、素因数分解を、ある関数の**周期**を見つける問題に帰着させることにある[^shor1997][^nielsen2010]。

1. 分解したい整数 N より小さい整数 a をランダムに選ぶ。
2. 関数 `f(x) = aˣ mod N`（a の x 乗を N で割った余り）は周期的に同じ値を繰り返す。その周期 r を見つける。
3. r が分かれば、古典計算で効率よく N の因数を求められる（多くの場合）。

周期の発見は古典計算機では難しいが、量子計算機では、すべての x の重ね合わせに対して `f(x)` を計算し、**量子フーリエ変換**（第2章参照）を施して測定することで、効率よく周期を見つけられる。
フーリエ変換が、周期的な信号からその周期（周波数）を取り出す操作であることを思い出せば、その役割を直観的に理解できる。

### 実現に必要な規模

ショアのアルゴリズムで実用的な暗号を破るには、大規模な誤り耐性のある量子計算機（第7章参照）が必要である。
ギドニーとエケローは 2021 年、雑音のある物理量子ビットに表面符号を用いた場合、2048 ビットの RSA 暗号を約 2000 万個の物理量子ビットで約 8 時間で破れると見積もった[^gidney2021]。
その後もアルゴリズムと誤り訂正の改良によって、必要な量子ビットの数の見積もりは下がってきている[^gidney2025]。
一方、執筆時点の量子計算機の物理量子ビットの数は、多いものでも数百から数千程度であり、誤りの率も十分に低くはない。

## グローバーのアルゴリズム

### 探索の高速化

1996 年、グローバーは、N 個の候補の中から条件を満たすものを探す問題を、約 √N 回の問い合わせで解く量子アルゴリズムを示した[^grover1996]。
構造のない探索では、古典計算機は平均で N/2 回程度の問い合わせが必要であり、グローバーのアルゴリズムは、これを二乗根の程度に減らす。

### 振幅増幅

グローバーのアルゴリズムは、次の操作を繰り返すことで、探している答えの確率振幅を少しずつ大きくしていく[^grover1996][^nielsen2010]。

1. すべての候補を等しい重みで重ね合わせた状態を作る。
2. 探している答えの確率振幅の符号だけを反転させる（オラクル）。
3. すべての確率振幅を、その平均値を中心に折り返す（拡散）。

これを約 √N 回繰り返すと、答えの確率振幅が 1 に近くなり、測定で高い確率で答えが得られる。
この**振幅増幅**の考え方は、多くの量子アルゴリズムの部品として使われている。

### 二次の高速化の意味

グローバーのアルゴリズムによる高速化は**二次**（二乗根）であり、ショアのアルゴリズムのような指数関数的な高速化ではない。
また、構造のない探索に対しては、これ以上の高速化はできないことが証明されている[^nielsen2010]。
さらに、量子計算機の一回の操作は、古典計算機の操作より遅く、誤り訂正のための大きなオーバーヘッドもかかる。
このため、二次の高速化が実用上の利益になるのは、問題が非常に大きい場合に限られると考えられている。
共通鍵暗号への影響については、第8章で扱う。

## 量子シミュレーション

### ファインマンの着想

量子計算の着想の出発点は、量子系のシミュレーションであった。
ファインマンは 1982 年、量子系を古典計算機でシミュレーションするには、粒子の数とともに指数関数的に大きな計算が必要になるが、量子力学に従う計算機を使えば効率よくシミュレーションできるはずだと提案した[^feynman1982]。
ロイドは 1996 年、局所的な相互作用をもつ量子系の時間発展を、量子計算機で効率よくシミュレーションできることを示した[^lloyd1996]。

### 応用への期待

量子シミュレーションは、量子計算機の最も有望な応用と考えられている。

- **化学**: 分子の電子の状態とエネルギーを正確に計算し、化学反応の仕組みや触媒の働きを理解する。たとえば、窒素固定にかかわる酵素の活性中心（FeMoco）の電子状態の計算は、量子計算機の応用の目標の一つとして、必要な資源が見積もられている[^reiher2017]。
- **材料**: 高温超伝導体などの、電子どうしが強く相互作用する物質の性質を理解する。
- **素粒子・原子核物理**: 古典計算機では扱いにくい場の量子論のシミュレーション。

### 期待の検証

ただし、化学の問題で量子計算機が古典計算機を指数関数的に上回るかについては、慎重な検討も行われている。
リーらは、量子化学の基底状態の計算について、指数関数的な量子優位性の根拠を検討し、多くの化学的に重要な問題では、古典的な計算手法も効率よく働く可能性があり、指数関数的な優位性の根拠はまだ十分ではないと論じた[^lee2023]。
量子シミュレーションの価値を確かめるには、量子計算機と、改良され続ける古典的な手法の両方を公平に比べる必要がある。

## 変分アルゴリズム

### NISQ の時代

プレスキルは 2018 年、誤り訂正のない、数十から数百の量子ビットからなる雑音のある量子計算機の時代を **NISQ**（noisy intermediate-scale quantum）と名づけた[^preskill2018]。
NISQ の計算機では、誤りが積み重なるため、長い量子回路を実行できない。
そこで、短い量子回路と古典計算機を組み合わせて使う方法が考案された。

### 変分量子固有値ソルバー

**変分量子固有値ソルバー**（VQE）は、パラメータで調整できる短い量子回路で試しの状態を作り、そのエネルギーを量子計算機で測定し、エネルギーが小さくなるようにパラメータを古典計算機で最適化することを繰り返す方法である[^peruzzo2014]。
量子化学の分子の基底状態のエネルギーを求めることなどが目標とされている。

### QAOA

**量子近似最適化アルゴリズム**（QAOA）は、組み合わせ最適化問題に対して、問題を表すハミルトニアンと、状態を混ぜるハミルトニアンを交互に作用させる回路を使い、そのパラメータを古典計算機で最適化する方法である[^farhi2014]。

### 課題

変分アルゴリズムには、大きな課題もある。
マクリーンらは、パラメータの多いランダムな量子回路では、最適化の勾配が量子ビットの数とともに指数関数的に小さくなり、学習が進まなくなる**不毛な台地**（barren plateau）の問題が生じることを示した[^mcclean2018]。
また、雑音によって結果の精度が限られることや、多数回の測定が必要になることも課題である。
変分アルゴリズムが、実用的な問題で古典的な手法を上回ることは、執筆時点ではまだ示されていない。

## 量子計算量理論

### 計算量のクラス

量子計算機で効率よく解ける問題のクラスを **BQP**（bounded-error quantum polynomial time）と呼ぶ[^bernstein1997]。
これは、量子計算機が多項式時間で、高い確率で正しい答えを出せる問題の集まりである。

| クラス | 意味 |
| --- | --- |
| P | 古典計算機で多項式時間で解ける問題 |
| BPP | 古典の確率的な計算で、多項式時間で高い確率で解ける問題 |
| BQP | 量子計算機で、多項式時間で高い確率で解ける問題 |
| NP | 答えの候補が正しいかを、多項式時間で確かめられる問題 |

### 分かっていること、分かっていないこと

BQP は BPP を含み、素因数分解は BQP に含まれる[^shor1997]。
しかし、素因数分解が BPP に含まれないこと（古典計算機では効率よく解けないこと）は証明されておらず、そう信じられているにすぎない。
同様に、BQP が BPP より真に大きいかどうかも、理論的には未解決である。

また、量子計算機が NP 完全問題（第2章で触れた組み合わせ最適化の難しい問題の多く）を効率よく解けるという根拠はなく、多くの研究者は解けないと考えている。
グローバーのアルゴリズムによる二次の高速化は、NP 完全問題を指数時間から多項式時間に変えるものではない。
「量子計算機はあらゆる組み合わせを同時に試すので、どんな難問も一瞬で解ける」という説明は誤りである。

### 量子アルゴリズムの「細則」

アーロンソンは、量子アルゴリズムによる高速化の主張を読むときには、データを量子状態として読み込む方法、出力から必要な情報を取り出す方法などの「細則」に注意すべきだと指摘した[^aaronson2015]。
たとえば、連立一次方程式を解く量子アルゴリズム（HHL）[^harrow2009] は、条件によっては指数関数的な高速化をもたらすが、入力の準備と出力の読み出しに強い制約がある。
さらに、タンは、ある推薦システムの問題について、量子アルゴリズムと同様の高速化が古典アルゴリズムでも得られることを示した（脱量子化）[^tang2019]。
量子アルゴリズムの価値は、最良の古典アルゴリズムとの比較によってはじめて評価できる。

## 量子優位性

### 量子優位性とは

**量子優位性**（quantum advantage、量子超越性 quantum supremacy とも）とは、量子計算機が、どのような古典計算機でも現実的な時間では行えない計算をやってのけることである[^preskill2012]。
実用的な意味があるかどうかは問わず、まず量子計算機が古典計算機を上回りうることを実験で示すことが、目標とされた。

### ランダム回路サンプリング

2019 年、アルートらは、53 個の超伝導量子ビットからなるプロセッサで、ランダムな量子回路の出力をサンプリングする課題を約 200 秒で実行し、最先端のスーパーコンピュータでは約 1 万年かかると見積もった[^arute2019]。
これに対しては、すぐに、古典計算機のより効率的なシミュレーションの方法によって、はるかに短い時間で実行できるという反論が出された[^pednault2019]。
その後も、量子計算機の改良と、古典的なシミュレーションの手法の改良が競い合っている。

### ボソンサンプリング

光子を使った量子優位性の実験も行われている。
アーロンソンとアルヒーポフは、多数の光子を光の回路に通したときの出力の分布をサンプリングする**ボソンサンプリング**が、古典計算機では難しいと考えられることを示した[^aaronson2013]。
2020 年、ジョンらは、光子を用いたボソンサンプリングの実験で、量子優位性を主張した[^zhong2020]。

### 実用的な価値に向けて

これらの実験の課題は、実用的な意味をもたないように意図的に選ばれたものであった。
次の目標は、実用的な価値のある問題で量子計算機が古典計算機を上回ることである。
キムらは 2023 年、127 量子ビットの超伝導量子プロセッサで、誤りの影響を後処理で軽減する手法を用いて、物理モデルの時間発展を、古典計算機での単純な厳密計算が難しい規模で計算したと報告した[^kim2023]。
しかし、この結果についても、古典的な近似手法で同等の計算ができるとする反論が相次いだ。

量子優位性をめぐるこうした応酬は、量子計算機の能力を測るには、つねに最良の古典的な手法と比べる必要があることを示している。
実用的な問題での明確な量子優位性の実現には、誤り訂正（第7章参照）による大規模な誤り耐性のある量子計算機が必要になると考えられている。

[^nielsen2010]: Michael A. Nielsen and Isaac L. Chuang, *Quantum Computation and Quantum Information*, 10th anniversary ed. (Cambridge: Cambridge University Press, 2010).

[^kitaev2003]: A. Yu. Kitaev, "Fault-Tolerant Quantum Computation by Anyons," *Annals of Physics* 303, no. 1 (2003): 2–30, https://doi.org/10.1016/S0003-4916(02)00018-0.

[^kadowaki1998]: Tadashi Kadowaki and Hidetoshi Nishimori, "Quantum Annealing in the Transverse Ising Model," *Physical Review E* 58 (1998): 5355–5363, https://doi.org/10.1103/PhysRevE.58.5355.

[^shor1997]: Peter W. Shor, "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer," *SIAM Journal on Computing* 26, no. 5 (1997): 1484–1509, https://doi.org/10.1137/S0097539795293172.

[^gidney2021]: Craig Gidney and Martin Ekerå, "How to Factor 2048 Bit RSA Integers in 8 Hours Using 20 Million Noisy Qubits," *Quantum* 5 (2021): 433, https://doi.org/10.22331/q-2021-04-15-433.

[^gidney2025]: Craig Gidney, "How to Factor 2048 Bit RSA Integers with Less than a Million Noisy Qubits," arXiv:2505.15917 (2025), https://arxiv.org/abs/2505.15917.

[^grover1996]: Lov K. Grover, "A Fast Quantum Mechanical Algorithm for Database Search," in *Proceedings of the 28th Annual ACM Symposium on Theory of Computing* (1996): 212–219, https://doi.org/10.1145/237814.237866.

[^feynman1982]: Richard P. Feynman, "Simulating Physics with Computers," *International Journal of Theoretical Physics* 21 (1982): 467–488, https://doi.org/10.1007/BF02650179.

[^lloyd1996]: Seth Lloyd, "Universal Quantum Simulators," *Science* 273, no. 5278 (1996): 1073–1078, https://doi.org/10.1126/science.273.5278.1073.

[^reiher2017]: Markus Reiher et al., "Elucidating Reaction Mechanisms on Quantum Computers," *Proceedings of the National Academy of Sciences* 114, no. 29 (2017): 7555–7560, https://doi.org/10.1073/pnas.1619152114.

[^lee2023]: Seunghoon Lee et al., "Evaluating the Evidence for Exponential Quantum Advantage in Ground-State Quantum Chemistry," *Nature Communications* 14 (2023): 1952, https://doi.org/10.1038/s41467-023-37587-6.

[^preskill2018]: John Preskill, "Quantum Computing in the NISQ Era and Beyond," *Quantum* 2 (2018): 79, https://doi.org/10.22331/q-2018-08-06-79.

[^peruzzo2014]: Alberto Peruzzo et al., "A Variational Eigenvalue Solver on a Photonic Quantum Processor," *Nature Communications* 5 (2014): 4213, https://doi.org/10.1038/ncomms5213.

[^farhi2014]: Edward Farhi, Jeffrey Goldstone, and Sam Gutmann, "A Quantum Approximate Optimization Algorithm," arXiv:1411.4028 (2014), https://arxiv.org/abs/1411.4028.

[^mcclean2018]: Jarrod R. McClean et al., "Barren Plateaus in Quantum Neural Network Training Landscapes," *Nature Communications* 9 (2018): 4812, https://doi.org/10.1038/s41467-018-07090-4.

[^bernstein1997]: Ethan Bernstein and Umesh Vazirani, "Quantum Complexity Theory," *SIAM Journal on Computing* 26, no. 5 (1997): 1411–1473, https://doi.org/10.1137/S0097539796300921.

[^aaronson2015]: Scott Aaronson, "Read the Fine Print," *Nature Physics* 11 (2015): 291–293, https://doi.org/10.1038/nphys3272.

[^harrow2009]: Aram W. Harrow, Avinatan Hassidim, and Seth Lloyd, "Quantum Algorithm for Linear Systems of Equations," *Physical Review Letters* 103 (2009): 150502, https://doi.org/10.1103/PhysRevLett.103.150502.

[^tang2019]: Ewin Tang, "A Quantum-Inspired Classical Algorithm for Recommendation Systems," in *Proceedings of the 51st Annual ACM SIGACT Symposium on Theory of Computing* (2019): 217–228, arXiv:1807.04271, https://arxiv.org/abs/1807.04271.

[^preskill2012]: John Preskill, "Quantum Computing and the Entanglement Frontier," arXiv:1203.5813 (2012), https://arxiv.org/abs/1203.5813.

[^arute2019]: Frank Arute et al., "Quantum Supremacy Using a Programmable Superconducting Processor," *Nature* 574 (2019): 505–510, https://doi.org/10.1038/s41586-019-1666-5.

[^pednault2019]: Edwin Pednault et al., "Leveraging Secondary Storage to Simulate Deep 54-Qubit Sycamore Circuits," arXiv:1910.09534 (2019), https://arxiv.org/abs/1910.09534.

[^aaronson2013]: Scott Aaronson and Alex Arkhipov, "The Computational Complexity of Linear Optics," *Theory of Computing* 9 (2013): 143–252, https://doi.org/10.4086/toc.2013.v009a004.

[^zhong2020]: Han-Sen Zhong et al., "Quantum Computational Advantage Using Photons," *Science* 370, no. 6523 (2020): 1460–1463, https://doi.org/10.1126/science.abe8770.

[^kim2023]: Youngseok Kim et al., "Evidence for the Utility of Quantum Computing before Fault Tolerance," *Nature* 618 (2023): 500–505, https://doi.org/10.1038/s41586-023-06096-3.
<!-- /MAGI -->

# 暗号への影響と耐量子暗号への移行

<!-- MAGI -->
> この章の本文は AI（MAGI）が出典をもとに書いた初稿で、専門家の査読はまだ受けていません。誤りや古くなった記述は、出典を添えた Issue または Pull Request で指摘してください。

## この章で扱うこと

量子計算機は、今日の暗号をどこまで脅かし、社会はそれにどう備えるのか。

第3章で見たように、ショアのアルゴリズムは、大規模な量子計算機があれば、現在広く使われている公開鍵暗号を破れることを示している。
一方で、そのような量子計算機はまだ存在せず、実現の時期も分かっていない。
それでも、暗号の移行には長い年月がかかり、今日盗まれた暗号文が将来解読されるおそれもあるため、各国は今から準備を進めている。
本章では、まず量子計算機が公開鍵暗号と、共通鍵暗号・ハッシュ関数に与える影響を区別して説明する。
次に、量子計算機でも破れないと考えられる**耐量子暗号**（ポスト量子暗号、PQC）の方式と、その標準化の経緯を扱う。
最後に、組織が実際に移行を進めるための実務を整理する。
量子の性質そのものを使う量子鍵配送は第4章で扱った。

## 公開鍵暗号への影響

### 公開鍵暗号の役割

インターネットの安全な通信（たとえば HTTPS で使われる TLS）では、主に二つの目的で**公開鍵暗号**が使われている。

- **鍵共有**: 初めて通信する相手と、共通鍵暗号で使う秘密の鍵を安全に共有する。
- **電子署名**: 通信相手やソフトウェアの更新が本物であることを確かめる。

現在広く使われている RSA 暗号の安全性は素因数分解の難しさに、楕円曲線暗号やディフィー・ヘルマン鍵共有の安全性は離散対数問題の難しさに基づいている。

### ショアのアルゴリズムによる脅威

ショアのアルゴリズム[^shor1997] は、素因数分解と離散対数問題の両方を、量子計算機で効率よく解く。
そのため、大規模な誤り耐性のある量子計算機（暗号解読に意味のある量子計算機、CRQC と呼ばれることがある）が実現すれば、これらの公開鍵暗号は、鍵の長さを多少伸ばしても破られてしまう[^bernstein2017]。
第3章と第7章で述べたように、2048 ビットの RSA 暗号を破るのに必要な物理量子ビットの数の見積もりは、研究の進展とともに下がってきている[^gidney2021]。

### 今収集し、後で解読する

量子計算機がまだ存在しなくても、脅威はすでに始まっていると考えられている。
攻撃者が、今日の暗号化された通信を記録・保存しておき、将来量子計算機が実現したときに解読する攻撃を、**今収集し、後で解読する**（harvest now, decrypt later）攻撃と呼ぶ。
医療の記録や国家の機密のように、長い年月にわたって秘密を保つ必要がある情報は、この攻撃の影響を特に受ける。

### モスカの不等式

モスカは、移行を始めるべき時期を考えるための、単純な目安を示した[^mosca2018]。

```text
x = 情報を秘密にしておく必要がある年数
y = 新しい暗号への移行にかかる年数
z = 暗号を破れる量子計算機が実現するまでの年数

x + y > z ならば、すでに対策が遅れている
```

z がいつになるかは不確かだが、x と y が長い場合、z がある程度先であっても、今から移行を始める必要がある。

## 共通鍵暗号とハッシュ関数への影響

### グローバーのアルゴリズムの影響

AES のような**共通鍵暗号**や、SHA-2・SHA-3 のような**ハッシュ関数**には、ショアのアルゴリズムのような効率的な量子攻撃は知られていない。
これらに対する主な量子攻撃は、グローバーのアルゴリズム（第3章参照）による鍵の総当たりの高速化である。
グローバーのアルゴリズムは、n ビットの鍵の総当たりにかかる手間を、約 `2ⁿ` から約 `2^(n/2)` に減らす[^grover1996]。

### 鍵を長くすれば対応できる

この影響は、鍵の長さを 2 倍にすれば打ち消せる。
たとえば、AES-128 の量子攻撃に対する安全性は 64 ビット相当に下がると単純には考えられるが、AES-256 を使えば 128 ビット相当の安全性が保たれる。
しかも、グローバーのアルゴリズムは並列化の効率が悪く、誤り訂正のための大きなオーバーヘッドもかかるため、実際の脅威は単純な計算より小さいと考えられている[^bernstein2017]。
米国国立標準技術研究所（NIST）は、AES-128 も含め、現在の共通鍵暗号は量子計算機に対しても当面は十分な安全性をもつという見方を示している[^nistir8547]。

| 暗号の種類 | 例 | 主な量子攻撃 | 影響と対策 |
| --- | --- | --- | --- |
| 公開鍵暗号（鍵共有・署名） | RSA、楕円曲線暗号、DH | ショアのアルゴリズム | 破られる。耐量子暗号への置き換えが必要 |
| 共通鍵暗号 | AES | グローバーのアルゴリズム | 安全性が下がる。鍵を長くすれば対応できる |
| ハッシュ関数 | SHA-2、SHA-3 | グローバーのアルゴリズムなど | 出力の長いものを使えば対応できる |

## 耐量子暗号の方式

### 考え方

**耐量子暗号**は、量子計算機でも効率よく解けないと考えられている数学の問題に基づく公開鍵暗号である[^bernstein2017]。
量子鍵配送と異なり、既存の計算機と通信網の上で、ソフトウェアとして動かせる。
ただし、その安全性は、量子計算機でも問題が難しいという「仮定」に基づいており、数学的に証明されているわけではない。

### 主な方式

耐量子暗号は、もとになる数学の問題によって、次のように分けられる。

| 方式 | もとになる問題 | 代表例 | 特徴 |
| --- | --- | --- | --- |
| 格子暗号 | 格子の中の短いベクトルを見つける問題、LWE 問題 | ML-KEM（Kyber）、ML-DSA（Dilithium） | 効率がよく、鍵や署名の大きさも比較的小さい。標準化の中心 |
| ハッシュベース署名 | ハッシュ関数の安全性 | SLH-DSA（SPHINCS+） | 安全性の仮定が最も少ない。署名が大きい |
| 符号ベース暗号 | 誤り訂正符号の復号の難しさ | HQC、Classic McEliece | 長い歴史がある。公開鍵が大きいものがある |
| 多変数多項式暗号 | 多変数の連立二次方程式を解く問題 | — | 署名が小さいものがある |
| 同種写像暗号 | 楕円曲線どうしの写像を見つける問題 | SIKE（破られた） | 鍵が小さいが、計算が遅い |

### 格子暗号と LWE

標準化の中心となった格子暗号の多くは、レゲフが 2005 年に提案した **LWE**（learning with errors）問題に基づいている[^regev2005]。
LWE は、わずかな誤差を加えた連立一次方程式から、元の解を求める問題である。
誤差がなければ簡単に解けるが、誤差があると、古典計算機でも量子計算機でも効率よく解く方法は知られていない。

### 破られた候補

耐量子暗号の候補の中には、標準化の過程で破られたものもある。
同種写像暗号の SIKE は、標準化の最終段階に残っていたが、2022 年に、キャストリックとデクルによって、古典計算機で約 1 時間で鍵を求められる攻撃が示された[^castryck2023]。
この出来事は、新しい暗号の安全性を、時間をかけて多くの研究者が検証することの重要性を示している。

## 標準化

### NIST の標準化プロジェクト

米国国立標準技術研究所（NIST）は 2016 年、耐量子暗号の公募を始め、世界中の研究者が提案した方式を、数回の審査を通じて評価した。
2024 年 8 月、NIST は最初の三つの標準を発表した[^fips203][^fips204][^fips205]。

| 標準 | 方式 | 用途 | もとの名前 |
| --- | --- | --- | --- |
| FIPS 203 | ML-KEM | 鍵共有（鍵カプセル化） | CRYSTALS-Kyber |
| FIPS 204 | ML-DSA | 電子署名 | CRYSTALS-Dilithium |
| FIPS 205 | SLH-DSA | 電子署名 | SPHINCS+ |

さらに、格子暗号とは異なる数学に基づく予備として、2025 年 3 月に符号ベースの鍵共有方式 HQC が追加の標準の候補に選ばれた[^nisthqc]。
署名方式 FN-DSA（FALCON）の標準化も進められている。

### 移行の期限

NIST は、移行の道筋を示す文書で、既存の量子に弱い公開鍵暗号を 2030 年までに非推奨とし、2035 年までに使用を禁止する方針案を示した[^nistir8547]。
米国国家安全保障局（NSA）は、国家安全保障のシステムについて、耐量子暗号への移行の計画（CNSA 2.0）を示している[^cnsa2]。

### 日本の動き

日本では、暗号技術の評価を行う CRYPTREC が、耐量子暗号の動向を調査し、ガイドラインを公開している[^cryptrec]。
金融庁は 2024 年、預金取扱金融機関の耐量子計算機暗号への対応に関する検討会の報告書をまとめ、金融機関に早期の準備を求めた[^fsa2024]。

## 移行の実務

### 暗号の移行の難しさ

暗号の移行は、単にソフトウェアを更新するだけでは済まない。
暗号は、ウェブブラウザ、サーバー、スマートフォン、IC カード、自動車、産業用の制御装置など、あらゆる場所に組み込まれている。
過去の暗号の移行（たとえば、ハッシュ関数 SHA-1 から SHA-2 への移行）にも、10 年以上の年月がかかった。

### 移行の手順

各国の機関が示している指針をもとに、移行の主な手順を整理する[^nistir8547][^fsa2024]。

1. **体制づくり**: 経営層の理解を得て、責任者と予算を決める。
2. **暗号の棚卸し**: どのシステムが、どの暗号を、どこで使っているかを洗い出す。これを**暗号資産の目録**（cryptographic inventory）と呼ぶ。
3. **優先順位づけ**: 情報を秘密にしておく必要がある期間（モスカの不等式の x）や、システムの重要度、移行のしやすさをもとに、優先順位をつける。
4. **移行**: 耐量子暗号に対応した製品やライブラリを導入し、システムを順に移行する。
5. **検証と監視**: 性能や互換性を検証し、新たな攻撃や標準の更新を監視する。

### ハイブリッド方式

移行の過渡期には、従来の暗号（楕円曲線暗号など）と耐量子暗号を組み合わせて使う**ハイブリッド方式**が広く採用されている。
どちらか一方が破られても、もう一方が安全であれば鍵は守られる。
主要なウェブブラウザやクラウドサービスでは、TLS の鍵共有に、楕円曲線暗号と ML-KEM を組み合わせたハイブリッド方式がすでに導入されている。

### 暗号の俊敏性

将来、耐量子暗号の一部にも弱点が見つかる可能性がある。
そのため、システムの設計の段階から、暗号の方式を容易に入れ替えられるようにしておく**暗号の俊敏性**（crypto agility）が重要とされている。

### 耐量子暗号の実装上の課題

耐量子暗号には、従来の暗号と比べて、次のような実務上の課題がある。

- 鍵や暗号文、署名が大きくなるため、通信量が増え、小さな機器では記憶容量が不足することがある。
- 新しい方式の実装には、処理時間の違いから秘密を推測するサイドチャネル攻撃への対策など、まだ経験の蓄積が少ない。
- 既存のプロトコルや規格、証明書の仕組みを、新しい方式に対応させる必要がある。

暗号の移行は、量子計算機の実現の時期が不確かな中で、長い時間をかけて進める必要がある社会全体の課題である。

[^shor1997]: Peter W. Shor, "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer," *SIAM Journal on Computing* 26, no. 5 (1997): 1484–1509, https://doi.org/10.1137/S0097539795293172.

[^bernstein2017]: Daniel J. Bernstein and Tanja Lange, "Post-Quantum Cryptography," *Nature* 549 (2017): 188–194, https://doi.org/10.1038/nature23461.

[^gidney2021]: Craig Gidney and Martin Ekerå, "How to Factor 2048 Bit RSA Integers in 8 Hours Using 20 Million Noisy Qubits," *Quantum* 5 (2021): 433, https://doi.org/10.22331/q-2021-04-15-433.

[^mosca2018]: Michele Mosca, "Cybersecurity in an Era with Quantum Computers: Will We Be Ready?," *IEEE Security & Privacy* 16, no. 5 (2018): 38–41, https://doi.org/10.1109/MSP.2018.3761723.

[^grover1996]: Lov K. Grover, "A Fast Quantum Mechanical Algorithm for Database Search," in *Proceedings of the 28th Annual ACM Symposium on Theory of Computing* (1996): 212–219, https://doi.org/10.1145/237814.237866.

[^nistir8547]: Dustin Moody et al., *Transition to Post-Quantum Cryptography Standards*, NIST Internal Report 8547 (initial public draft) (Gaithersburg, MD: National Institute of Standards and Technology, 2024), https://doi.org/10.6028/NIST.IR.8547.ipd.

[^regev2005]: Oded Regev, "On Lattices, Learning with Errors, Random Linear Codes, and Cryptography," in *Proceedings of the 37th Annual ACM Symposium on Theory of Computing* (2005): 84–93, https://doi.org/10.1145/1060590.1060603.

[^castryck2023]: Wouter Castryck and Thomas Decru, "An Efficient Key Recovery Attack on SIDH," in *Advances in Cryptology – EUROCRYPT 2023*, Lecture Notes in Computer Science 14008 (Cham: Springer, 2023), 423–447, https://doi.org/10.1007/978-3-031-30589-4_15.

[^fips203]: National Institute of Standards and Technology, *Module-Lattice-Based Key-Encapsulation Mechanism Standard*, FIPS 203 (2024), https://doi.org/10.6028/NIST.FIPS.203.

[^fips204]: National Institute of Standards and Technology, *Module-Lattice-Based Digital Signature Standard*, FIPS 204 (2024), https://doi.org/10.6028/NIST.FIPS.204.

[^fips205]: National Institute of Standards and Technology, *Stateless Hash-Based Digital Signature Standard*, FIPS 205 (2024), https://doi.org/10.6028/NIST.FIPS.205.

[^nisthqc]: National Institute of Standards and Technology, "NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption," news release, March 11, 2025, https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption.

[^cnsa2]: National Security Agency, "Announcing the Commercial National Security Algorithm Suite 2.0," Cybersecurity Advisory (2022), https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF.

[^cryptrec]: CRYPTREC, 「耐量子計算機暗号の研究動向調査報告書」, https://www.cryptrec.go.jp/.

[^fsa2024]: 金融庁「預金取扱金融機関の耐量子計算機暗号への対応に関する検討会 報告書」（2024 年 11 月）, https://www.fsa.go.jp/.
<!-- /MAGI -->

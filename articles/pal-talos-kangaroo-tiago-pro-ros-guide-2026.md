---
title: "PAL Robotics TALOS / KANGAROO / TIAGo Pro 徹底比較 2026：EtherCATトルク制御・50〜60kg軽量二足・ROS 2移動操作の欧州研究標準"
emoji: "🔬"
type: "tech"
topics: ["robotics", "humanoid", "ros2", "palrobotics", "research"]
published: true
---

中国・米国のスタートアップが派手な新モデルを毎週のように発表するなか、欧州の国立研究所やトップ大学の制御研究室で「論文の再現性と 5 年以上の運用信頼性」を理由に選ばれ続けているのが、スペイン・バルセロナ **PAL Robotics** の研究プラットフォーム群です。

同社の現行ラインナップは、**EtherCAT トルク制御の大型リファレンス「TALOS（175 cm・95 kg）」**、**50〜60 kg 帯へ軽量化したモジュラー二足「KANGAROO PRO（Lite / Standard / Plus）」**、そして **ROS 2・7 軸アーム・270 分稼働（参考）の移動マニピュレータ「TIAGo / TIAGo Pro」** の 3 本柱で構成されています。本記事では、検証済みスタジオ画像 6 枚（**TALOS ×2 視点・KANGAROO ×2 視点・REEM-C** と新世代欧州競合 **Agile ONE SN**）を用い、ROS 研究者視点での選び方と日本導入時の現実解を解説します。

---

## 1. TALOS / KANGAROO PRO / REEM-C / TIAGo 系譜 スペック比較表

| モデル / 構成 | 形態 | 全高 | 本体重量 | 制御・通信・拡張の特徴 | 根拠区分 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TALOS** | 大型二足 | **1,750 mm** | **95 kg** | **トルクセンシング・EtherCAT 通信**・頭部/グリッパー交換可 | **公式** |
| **KANGAROO PRO Lite (2025)** | 軽量二足 | **1,520 mm** | **50 kg** | モジュラー構成・2025 データシート最軽量版 | **公式** |
| **KANGAROO PRO Standard (2025)** | 二足 | **1,580 mm** | **55 kg** | 標準研究構成 | **公式** |
| **KANGAROO PRO Plus (2025)** | 二足 | **1,580 mm** | **60 kg** | 拡張上位構成 | **公式** |
| **REEM-C** | 二足 | **1,650 mm** | **80 kg** | **足首・手首トルクセンサー**・Linux / Ubuntu / ROS | **公式** |
| **TIAGo / TIAGo Pro** | 車輪＋単腕/双腕 | 1,450 mm（TIAGo 参考） | 70 kg（TIAGo 参考） | **TIAGo Pro Arm：7 軸・ROS 2・クイックツール交換（公式）**<br>TIAGo 参考：可搬 3 kg・1.5 m/s・**270 分稼働** | 公式 / 参考 |
| **TIAGo Base / OMNI Base** | 移動台車単体 | 低床ベース | **47 kg / 55 kg**（公式） | 差動二輪（Base）または 4 メカナム全方向（OMNI） | **公式** |

> ※ 公開固定定価（USD / EUR / JPY）はなく、すべて大学・研究機関・法人向け個別見積りとなります。

---

## 2. 欧州 ROS 研究機 6 視点チェック（検証済み 6 画像）

### ① TALOS — トルクセンシング × EtherCAT の欧州全身制御リファレンス

![PAL Robotics TALOS スタジオ画像](https://shenjida.com/assets/img/robots/pal-robotics-talos-dad8d1c268-v2-1440.webp)

**TALOS**（公式：**175 cm・95 kg**）は、単なる位置制御デモ機ではなく、**関節トルクセンシングとリアルタイム EtherCAT 通信** を備えた本格制御研究機です。欧州の複数のロボティクス拠点で全身モデル予測制御（WBC / MPC）や不整地歩行、高剛性マニピュレーションのベンチマークとして長年稼働してきた実績が最大の資産です。

---

### ② TALOS（別アングル）— 95 kg 級ゆえの施設要件

![PAL Robotics TALOS 別アングル画像](https://shenjida.com/assets/img/robots/pal-robotics-talos-6f8c2dbc05-v2-1080.webp)

一方で **95 kg** という質量は、大学の中小規模ラボにとっては運用負担が大きく、専用の天井ガントリー（吊り下げ安全治具）や複数名のオペレーターが前提になります。この重量課題を解決するために生まれたのが次の **KANGAROO** です。

---

### ③ KANGAROO PRO — 50〜60 kg 帯へ大幅軽量化したモジュラー二足

![PAL Robotics KANGAROO スタジオ画像](https://shenjida.com/assets/img/robots/pal-robotics-kangaroo-164111912b-v2-1440.webp)

2025 年の公式データシートで **PRO Lite（1.52 m / 50 kg）・PRO Standard（1.58 m / 55 kg）・PRO Plus（1.58 m / 60 kg）** の 3 構成が示された **KANGAROO** は、TALOS 比で **35〜45 kg もの軽量化** を達成した次世代ロコモーション研究プラットフォームです。

---

### ④ KANGAROO（別アングル）— 可変構成による長期研究への適応

![PAL Robotics KANGAROO 別アングル画像](https://shenjida.com/assets/img/robots/pal-robotics-kangaroo-214aca89b5-v2-1080.webp)

最新カタログでは **「KANGAROO configurable platform」** としてニーズに応じたモジュラー構成が案内されており、最初は脚部・動的歩行研究から始めて段階的に上半身・センサーを拡張するといった大学予算に合わせた計画が立てやすくなっています。

---

### ⑤ REEM-C — 足首・手首トルクセンサーと Ubuntu / ROS の長寿標準

![PAL Robotics REEM-C スタジオ画像](https://shenjida.com/assets/img/robots/pal-robotics-reem-c-7281735c2b-v2-1440.webp)

**REEM-C**（公式：**165 cm・80 kg**）は、足首と手首のトルクセンサー＋**Linux / Ubuntu / ROS** というオープンな構成で、長年にわたり欧州ロボティクス研究の土台を支えてきた実績機です。新規導入では KANGAROO や TALOS が中心になりますが、先行論文の資産継承という面で今なお重要な比較軸です。

---

### ⑥ 欧州新世代ライバル比較：Agile ONE SN — NVIDIA Jetson Thor / GR00T 1.7 路線との対比

![Agile Robots Agile ONE SN スタジオ画像](https://shenjida.com/assets/img/robots/agile-robots-agile-one-sn-edc9070dec-v2-1440.webp)

同じ欧州拠点（ミュンヘン）から 2026 年 10 月に登場した **Agile ONE SN**（公式：**140 cm・40〜43 kg・最大 71 DoF・NVIDIA Jetson Thor 2,070 TFLOPS / 128 GB・GR00T 1.7 VLA・Wi-Fi 7**）と並べると、両者の思想差が一目瞭然になります。

- **PAL Robotics（TALOS / KANGAROO / TIAGo Pro）**：制御理論・EtherCAT・ROS / ROS 2 の透明性・欧州アカデミアでの 20 年の保守実績に強み
- **Agile ONE SN**：NVIDIA Isaac / GR00T 1.7 VLA と軽量 40 kg 筐体による現代的 AI 学習ワークフローに強み

---

## 3. 二足より「TIAGo / TIAGo Pro」が実は一番実用的な理由

PAL Robotics を検討する日本の研究チームが見落としがちな最重要ポイントが、**車輪型移動マニピュレータ TIAGo / TIAGo Pro** の完成度です。

- **単腕・双腕・差動二輪（TIAGo Base 47 kg）・全方向 4 メカナム（TIAGo OMNI Base 55 kg）**を自由に組み合わせ可能
- **TIAGo Pro Arm** は公式仕様で **7 軸・ROS 2 開発アクセス・クイックツールチェンジャー** に対応
- TIAGo の参考仕様では **可搬 3 kg・1.5 m/s・稼働 270 分（4.5 時間）** と長時間実験に耐える設計

「研究テーマが二足歩行そのものではない（ナビゲーション・把持・VLA・HRI が本題）」のであれば、二足機より **TIAGo Pro** を選んだ方が 1 日あたりの実験回数と安全マージンが劇的に向上します。

---

## 4. 日本の研究機関・企業から見た現実的な検討ポイント

- **日本国内の常設正規代理店・レンタル網は未整備**：2026 年末〜2027 年初時点で、当社日本市場 DB に PAL Robotics の常設日本代理店・即時レンタル窓口は登録されていません。バルセロナ本社との直接交渉（英語仕様確認・研究機関向け輸入手配・消費税 10%・修理時の欧州返送または部品供給契約）が基本になります。
- **日本国内でまず ROS 2 研究環境を素早く立ち上げたい場合**：予算と日本語サポート・国内代理店を優先するなら、国内正規網とレンタルが揃う **Unitree G1 EDU**（国内実売参考約 600 万円〜：GMO AI＆ロボティクス / TechShare 等）、**Booster T1/K1**（エルザ ジャパン / スイッチサイエンス）、**LimX TRON 1 / Oli**（ロボットバンク / トロン株式会社）と並べて総所有コスト（TCO）を比較するのが堅実です。

---

## 5. よくある質問（FAQ）

**Q1. 二足歩行研究で TALOS と KANGAROO PRO のどちらを選ぶべきですか？**
十分な吊り下げ設備と予算があり、95 kg 級の剛性と EtherCAT トルク制御の既存論文資産を直接活かしたいなら **TALOS**。より軽量（50〜60 kg）で取り回しやすく、モジュラー構成で段階拡張したいなら **KANGAROO PRO** が適しています。

**Q2. TIAGo Pro は ROS 2 に対応していますか？**
はい。PAL Robotics 公式仕様で **TIAGo Pro Arm（7 軸）** に **ROS 2 開発アクセス** とクイックツールチェンジャーが明記されており、移動マニピュレーション・知覚・VLA 研究向けのオープン環境として設計されています。

**Q3. PAL Robotics の価格帯は Unitree G1 など中国勢と同じですか？**
いいえ。公開定価はありませんが、欧州設計・少量多品種の高信頼研究機であるため、量産型の中国製小型二足（Unitree G1 ベース約 338 万円〜等）とは価格帯が大きく異なります。研究費規模と必要とする長期保守・制御仕様に応じて選定してください。

---

## まとめ

PAL Robotics の **TALOS・KANGAROO PRO・TIAGo Pro** は、流行の派手さよりも**「EtherCAT トルク制御・ROS / ROS 2 の透明性・20 年続く学術サポート」**を重視する研究者にとって、2026 年も欧州最高峰のベンチマークであり続けています。二足制御なら **KANGAROO PRO / TALOS**、移動操作・VLA なら **TIAGo Pro**――研究目的に合わせた明確な使い分けが導入成功の鍵です。

データ参考：[Shenjida](https://shenjida.com/)

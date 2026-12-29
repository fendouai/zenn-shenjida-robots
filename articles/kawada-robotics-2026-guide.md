---
title: "カワダロボティクス（Kawada Robotics）2026年完全ガイド：NEXTAGE と HRP-2/3/4 の公式仕様・ROS対応を徹底整理"
emoji: "🇯🇵"
type: "tech"
topics: ["robotics", "humanoid", "ros", "japan", "hardware"]
published: true
---

日本のヒューマノイド・双腕ロボット産業を語るうえで欠かせないのが、**カワダロボティクス株式会社（Kawada Robotics）** です。産業技術総合研究所（AIST）との共同開発による歴史的二足プラットフォーム **「HRP-2 / HRP-3 / HRP-4」** の実績を土台に、工場の生産現場で人と協働する双腕上半身ロボット **「NEXTAGE（ネクステージ）」** シリーズを長年にわたり商用供給しています。

本記事では、Shenjida の検証済みスタジオ画像 **6点** と公式サイト掲載スペックに基づき、**産業向け NEXTAGE と研究向け OPEN モデル、そして HRP 系譜** をわかりやすく整理します。

---

## 1. 企業プロフィール

| 項目 | 詳細 |
| :--- | :--- |
| **企業名** | カワダロボティクス株式会社（Kawada Robotics Corporation） |
| **拠点** | 日本（JP） |
| **主力製品** | **NEXTAGE (NXA) / NEXTAGE Fillie**（産業協働）· **NXA OPEN / Fillie OPEN**（ROS 研究用） |
| **歴史的二足系譜** | **HRP-2 Promet · HRP-3 Promet Mk-II · HRP-4** |
| **公式サイト** | kawadarobot.co.jp / nextage.kawadarobot.co.jp |

---

## 2. 主要6モデルの検証済み画像と公式仕様

### ① NEXTAGE (NXA) — 製造現場向けの定番双腕協働モデル

![Kawada Robotics NEXTAGE NXA](https://shenjida.com/assets/img/robots/kawada-robotics-nextage-nxa-a41567bc8f-v2-1440.webp)

- **公式仕様（nextage.kawadarobot.co.jp/specification/en）**：
  - 本体質量：**36 kg**（ロボット本体のみ）
  - 自由度：**15 軸**（両腕各 6 軸 + 首 2 軸 + 腰 1 軸）
  - 片腕可搬重量：**2.5 kg** · 繰り返し精度：**±0.03 mm**（2.5 kg 負荷条件）
  - ツールインターフェース：**ISO 9409-1:2004 / JIS B 8436:2005** 準拠
  - 動作温度：**5–40 °C**
- **用途**：製造ラインでの単純反復作業・組立・検査など、人との屋内協働タスク

### ② NEXTAGE (NXA) OPEN — ROS 対応の研究開発プラットフォーム

![Kawada Robotics NEXTAGE NXA OPEN](https://shenjida.com/assets/img/robots/kawada-robotics-nextage-nxa-open-fc89d94c2e-v2-1440.webp)

- **公式仕様（nextage.kawadarobot.co.jp/open/en）**：
  - 本体質量：**36 kg**（架台除く）
  - 自由度：**15 軸**（片腕 6 軸 + 首 2 軸 + 腰 1 軸）
  - 片腕可搬：**2.5 kg** · 繰り返し精度：**±0.03 mm** · 動作温度：**5–40 °C**
- **用途**：大学・企業研究所における **ROS 互換デバイス連携・ヒューマノイド操作研究**

### ③ NEXTAGE Fillie — 小型・軽量な双腕協働ロボット

![Kawada Robotics NEXTAGE Fillie](https://shenjida.com/assets/img/robots/kawada-robotics-nextage-fillie-b98e831516-v2-1440.webp)

- **公式仕様（nextage.kawadarobot.co.jp/fillie）**：
  - 本体質量：**28.5 kg**（本体のみ）
  - 自由度：**15 軸**（片腕 6 軸 + 首 2 軸 + 腰 1 軸）
  - 片腕可搬：**1.5 kg** · 繰り返し精度：**±0.05 mm** · 動作温度：**5–40 °C**
- **特徴**：NXA よりさらに軽量・コンパクトな設置性を活かし、電子部品・小物組立など省スペース工程に適しています（研究用の **Fillie OPEN**：本体 29 kg も展開）。

### ④ HRP-2 Promet — 日本の二足研究を牽引した象徴的モデル

![Kawada Robotics HRP-2 Promet](https://shenjida.com/assets/img/robots/kawada-robotics-hrp-2-23d6983054-v2-1440.webp)

- **公式記録（nextage.kawadarobot.co.jp/4391926）**：
  - 全高：**154 cm（1,540 mm）** · 質量：**58 kg** · 自由度：**30 軸**
- **歴史的意義**：国内外の多くの研究機関に導入され、二足歩行・全身運動制御研究の共通基盤として数多くの論文を生み出しました。

### ⑤ HRP-3 Promet Mk-II — 屋外・過酷環境対応の 42 軸プラットフォーム

![Kawada Robotics HRP-3 Promet Mk-II](https://shenjida.com/assets/img/robots/kawada-robotics-hrp-3-52133a40b1-v2-1440.webp)

- **公式記録**：
  - 全高：**160 cm（1,600 mm）** · 質量：**68 kg** · 自由度：**42 軸**
- **特徴**：防塵・防滴など現場環境を意識した設計と多関節化を実現した、HRP シリーズの節目となる大型研究機です。

### ⑥ HRP-4 — 39 kg の軽量スリム二足プラットフォーム

![Kawada Robotics HRP-4](https://shenjida.com/assets/img/robots/kawada-robotics-hrp-4-f2b9d6427e-v2-1440.webp)

- **公式記録**：
  - 全高：**151 cm（1,510 mm）** · 質量：**39 kg** · 自由度：**34 軸**
- **特徴**：軽量・スリムな筐体で高い運動性能を両立し、全身制御や人間協調研究に広く活用された名機です。

---

## 3. 横断比較表

| モデル | 形態 / 区分 | 全高 / 質量 | 自由度 | 片腕可搬 / 精度 | 主な用途 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **NEXTAGE (NXA)** | 双腕上半身（産業） | 本体 **36 kg** | **15 軸** | **2.5 kg / ±0.03 mm** | 工場協働・組立・検査 |
| **NEXTAGE NXA OPEN** | 双腕上半身（研究） | 本体 **36 kg** | **15 軸** | **2.5 kg / ±0.03 mm** | ROS 連携・研究開発 |
| **NEXTAGE Fillie** | 小型双腕（産業） | 本体 **28.5 kg** | **15 軸** | **1.5 kg / ±0.05 mm** | 省スペース組立 |
| **HRP-2 Promet** | 二足（歴史的実績） | **1,540 mm / 58 kg** | **30 軸** | — | 二足歩行基礎研究 |
| **HRP-3 Promet Mk-II** | 二足（過酷環境） | **1,600 mm / 68 kg** | **42 軸** | — | 現場環境・多関節研究 |
| **HRP-4** | 軽量二足 | **1,510 mm / 39 kg** | **34 軸** | — | 全身制御・協調研究 |

---

## 4. 技術的な強みと現実的な制約

### 強み
1. **日本国内メーカーならではの信頼性・サポート**：日本語での技術相談、JIS / ISO 準拠の機械インターフェース、工場導入の実績・安全設計が揃っており、国内製造業・大学にとって導入障壁が極めて低いです。
2. **産業精度（±0.03 mm）と ROS 研究（OPEN 版）の両立**：単なるデモ機ではなく、繰り返し精度 **±0.03 mm（NXA）** の産業品質を保ったまま、OPEN 版で ROS 研究にもそのまま使える希少なプラットフォームです。
3. **HRP 系譜で培った全身ロボティクス知見**：HRP-2（58 kg）→ HRP-3（68 kg）→ HRP-4（39 kg）の開発経験が、NEXTAGE の信頼性と機構設計に直結しています。

### 現実的な制約
1. **現行主力は「脚なし双腕」**：最新の商用ラインナップ（NEXTAGE）は上半身双腕型が中心であり、最新の低価格フルサイズ二足歩行ロボット（Unitree G1 等）を求める場合は別カテゴリの選定になります。
2. **価格の個別見積もり**：公式公開小売価格は記載されておらず、案件構成・安全装置・ハンドオプションを含めた B2B 見積もりが基本です。

---

## 5. よくある質問（FAQ）

**Q1. 製造ライン向けには NEXTAGE NXA と Fillie のどちらを選ぶべき？**
**2.5 kg 可搬・±0.03 mm 精度** が必要な標準工程なら **NXA（36 kg）**、**1.5 kg 以下** の小物作業や設置スペース制約が厳しい工程なら **Fillie（28.5 kg）** が適しています。

**Q2. 大学の研究室で ROS を使った両腕・VLA 研究に使えますか？**
はい。**NXA OPEN** および **Fillie OPEN** は ROS 互換デバイスとの連携・研究用途を前提とした公式モデルとして提供されています。

**Q3. HRP-2 / 3 / 4 は現在も新規購入できますか？**
HRP シリーズは主に歴史的・国家プロジェクトおよび研究実績機として記録されており、現在カワダロボティクスが中心的に商用提案しているのは **NEXTAGE シリーズ** です。最新状況は公式サイトへ直接お問い合わせください。

---

データ参考：[Shenjida](https://shenjida.com/)

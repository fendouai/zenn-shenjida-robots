---
title: "Agile Robots（アジャイル・ロボッツ）2026年完全ガイド：Agile ONE・S・SN（Jetson Thor / GR00T 1.7）の公式仕様"
emoji: "🤖"
type: "tech"
topics: ["robotics", "humanoid", "nvidia", "isaac", "ai"]
published: true
---

ドイツ・ミュンヘンと中国を拠点とする **Agile Robots（アジャイル・ロボッツ / 思霊機器人）** は、精密力制御ロボットアーム（Diana / Thor）の産業実績を背景に、次世代ヒューマノイド **「Agile ONE」シリーズ** を展開しています。

特に **2026年10月発表の「Agile ONE SN」** は、**NVIDIA Jetson Thor（2,070 TFLOPS FP4 / 128 GB）・Isaac GR00T 1.7 VLA・合計 71 自由度（本体 31 + 双手 20×2）・Wi-Fi 7・Isaac Sim / Isaac Lab 用 URDF/USD 公開** という、Physical AI 研究開発の最前線をそのまま詰め込んだ構成で注目されています。

本記事では、Shenjida の検証済みスタジオ画像 **5点** と公式仕様に基づき、**Agile ONE 系譜と欧州研究機との比較** を整理します。

---

## 1. 企業プロフィール

| 項目 | 詳細 |
| :--- | :--- |
| **企業名** | Agile Robots SE（思霊機器人 / アジャイル・ロボッツ） |
| **拠点** | ドイツ・ミュンヘン / 中国 |
| **主力ヒューマノイド** | **Agile ONE**（産業フルサイズ）・**Agile ONE S**（研究軽量）・**Agile ONE SN**（NVIDIA 統合版） |
| **ソフトウェア基盤** | **NVIDIA Isaac ROS / Isaac Teleop / GR00T 1.7 VLA / SONIC** |
| **公式サイト** | agile-robots.com / agile-robots.cn |

---

## 2. 主要モデルと競合比較（検証済み 5 画像）

### ① Agile ONE — 174 cm / 69 kg の産業・物流フラッグシップ

![Agile Robots Agile ONE](https://shenjida.com/assets/img/robots/agile-robots-agile-one-33911ae384-v2-1440.webp)

- **公式製品ページ仕様（agile-robots.com）**：
  - 全高：**174 cm（1,740 mm）** · 質量：**69 kg**
  - 最高歩行速度：**2 m/s** · 可搬重量：**20 kg**（※片腕/両腕内訳はページ上非分割表記）
  - ハンド：モジュラー指（ハンド部 21 関節）＋ 力/触覚センサー内蔵
  - センサー：カメラ · LiDAR · 近接センサー
- **価格**：公開小売価格なし（B2B 個別見積もり）

### ② Agile ONE S — 40 kg（本体）のオープン研究向けコンパクト機

![Agile Robots Agile ONE S](https://shenjida.com/assets/img/robots/agile-robots-agile-one-s-8767a6dc13-v2-1440.webp)

- **公式製品ページ仕様（ハンド除く本体構成）**：
  - 全高：**140 cm（1,400 mm）** · 本体質量：**40 kg**
  - 本体自由度：**31 軸** · 片腕可搬：**3 kg**
  - ハンド選択：**9 軸 4 指器用ハンド** または **1 軸 2 指グリッパー**
  - 演算器：**NVIDIA Jetson Thor ＋ Intel Core i3 N305 ベースモジュール**
  - センサー・資産：頭部/腰部/背面 RGB-D · 腰部 3D LiDAR · **オープンスタック / URDF・USD 公開**

### ③ Agile ONE SN — 2026年10月発表・最大 71 自由度 & GR00T 1.7 統合版

![Agile Robots Agile ONE SN](https://shenjida.com/assets/img/robots/agile-robots-agile-one-sn-edc9070dec-v2-1440.webp)

- **公式グローバル発表 / 中国技術表仕様**：
  - 全高：**140 cm（1,400 mm）** · 質量：**40 kg（中国表本体）/ 43 kg（グローバル発表）**
  - 自由度：**本体 31 軸（Wuji ハンド各 20 軸装着時：合計 71 自由度）**
  - 片腕可搬：**最大 3 kg** · 最大関節トルク：**最大 140 N·m**
  - 演算器：**NVIDIA Jetson Thor（2,070 TFLOPS FP4 · 128 GB メモリ）＋ Intel Core i3 N305**
  - 通信：**Wi-Fi 7 · Bluetooth**
  - 標準ソフト：**NVIDIA Isaac ROS · Isaac Teleop · GR00T 1.7 VLA · SONIC 全身制御**（Isaac Sim / Isaac Lab 用 **URDF / USD** 提供）

### ④ A2 Max（外部リファレンス参照記録）

![Agile Robots A2 Max](https://shenjida.com/assets/img/robots/agile-robots-a2-max-2f55c3f163-v2-1440.webp)

- **外部 DB 参照値（humanoid.guide / レビュー待ち）**：**25 自由度** 記載
- **注意点**：メーカー公式の現行主力は **Agile ONE / ONE S / ONE SN** です。導入比較時は必ず公式サイトの一次仕様を参照してください。

### ⑤ 欧州比較：PAL Robotics TALOS（大型研究機の対比）

![PAL Robotics TALOS](https://shenjida.com/assets/img/robots/pal-robotics-talos-dad8d1c268-v2-1440.webp)

同じく欧州で高い実績を持つ **PAL Robotics TALOS（175 cm / 95 kg）** がクラシックな高剛性・トルク制御研究機であるのに対し、**Agile ONE S / SN（140 cm / 40–43 kg）** は **Jetson Thor・GR00T 1.7・Isaac Sim 資産** を前提とした次世代 AI 原生研究プラットフォームとして際立っています。

---

## 3. 横断比較表

| モデル | 区分 | 全高 | 質量 | 自由度 | 演算 / 主な特徴 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Agile ONE** | 産業・物流 | **1,740 mm** | **69 kg** | ハンド21関節 | **2 m/s・可搬 20 kg**・力/触覚ハンド |
| **Agile ONE S** | 研究コンパクト | **1,400 mm** | **40 kg** (本体) | **31 軸** (+ハンド) | Jetson Thor・URDF/USD 公開 |
| **Agile ONE SN** | Physical AI 最新 | **1,400 mm** | **40–43 kg** | **31 軸（最大 71）** | **2,070 TFLOPS FP4・GR00T 1.7・Wi-Fi 7** |
| **PAL TALOS（比較）** | 欧州大型研究 | 1,750 mm | 95 kg | 大型研究構成 | 伝統的トルク制御・学術実績 |

---

## 4. 技術的な強みと現実的な制約

### 強み
1. **NVIDIA Physical AI スタックへの完全統合**：**Agile ONE SN** は Jetson Thor（128 GB）、Isaac ROS、GR00T 1.7 VLA、URDF/USD アセットが最初から揃っており、研究室の立ち上げ工数を大幅に削減します。
2. **コンパクトな 140 cm / 40–43 kg 筐体で最大 71 自由度**：フルサイズ産業機（69–95 kg）より安全・省スペースに扱え、しかも双腕 20 軸多指ハンドまで拡張可能です。
3. **Wi-Fi 7 & 140 N·m トルク**：大容量テレオペ・マルチカメラ映像伝送（頭部・手首・腹部・背面）を見据えた通信・センサー設計です。

### 現実的な制約
1. **公開小売価格の不在**：Agile ONE / S / SN いずれも一般向け定価は非公開で、B2B・研究機関向けの個別見積もりとなります。
2. **日本国内チャネルの不在**：2026年12月時点で、当社データベースに **日本国内の Agile Robots ヒューマノイド正規販売・レンタル窓口は登録されていません**。

---

## 5. よくある質問（FAQ）

**Q1. Agile ONE S と Agile ONE SN の主な違いは？**
どちらも **140 cm / 31 軸本体 / 片腕 3 kg / Jetson Thor** をベースにしていますが、**Agile ONE SN** は 2026年10月発表の拡張構成で、**両手 Wuji ハンド（各 20 軸・計 71 自由度）・GR00T 1.7 VLA・Wi-Fi 7** が明示されています。

**Q2. 工場向けには Agile ONE と ONE SN のどちらを選ぶべき？**
重い荷物の搬送や 2 m/s 歩行が求められる現場なら **Agile ONE（174 cm / 69 kg / 20 kg）**、VLA や器用な双腕操作の AI 研究開発なら **ONE S / SN** が適しています。

**Q3. 日本から Agile ONE SN を購入・評価できますか？**
現時点では国内正規ヒューマノイド代理店は未確認のため、公式サイト（agile-robots.com / .cn）からの直接相談、または国内代理店網が整備された **Unitree・Booster・ROBOTIS** との比較検討をおすすめします。

---

データ参考：[Shenjida](https://shenjida.com/)

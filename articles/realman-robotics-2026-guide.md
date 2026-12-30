---
title: "RealMan Robotics（リアルマン / 睿尔曼）2026年完全ガイド：RealBot-01・S2・L2 と昇降式双腕プラットフォーム"
emoji: "🤖"
type: "tech"
topics: ["robotics", "humanoid", "ai", "china", "hardware"]
published: true
---

超軽量ロボットアーム（RM65 / RM75 / ECO65 など、本体 **7–8 kg 帯で可搬 5 kg**）で具身智能（Embodied AI）開発者から広く採用されている **RealMan Robotics（リアルマン / 睿尔曼智能）** は、その軽量アーム技術をベースに **車輪型ヒューマノイド「RealBot」シリーズ（01 / S2 / L2）** および **昇降式単腕・双腕モバイルプラットフォーム** を展開しています。

二足歩行のバランス制御コストをあえて外し、**「実環境での物体操作・データ収集・研究 PoC をすぐ回せる安定プラットフォーム」** に徹しているのが大きな特徴です。

本記事では、Shenjida の検証済みスタジオ画像 **5点** と公式サイト掲載仕様に基づき、RealMan の主要ヒューマノイド／モバイル双腕ラインナップを整理します。

---

## 1. 企業プロフィール

| 項目 | 詳細 |
| :--- | :--- |
| **企業名** | RealMan Robotics（睿尔曼智能 / リアルマン） |
| **拠点** | 中国（CN） |
| **主力ヒューマノイド** | **RealBot-01 · RealBot-S2 · RealBot-L2**（車輪型・昇降式ヒューマノイド） |
| **モバイルプラットフォーム** | **Dual-Arm Lift**（双腕昇降）・**Single-Arm Lift**（単腕昇降） |
| **アーム基盤** | **RM65 / RM75 / ECO65 / RML63**（超軽量協働アーム群） |
| **公式サイト** | realman-robotics.com |

---

## 2. 主要5モデルの検証済み画像と仕様

### ① RealBot-01 — 21能動自由度のフラッグシップ車輪型ヒューマノイド

![RealMan Robotics RealBot-01](https://shenjida.com/assets/img/robots/realman-robotics-realbot-01-be68c685ef-v2-1440.webp)

- **公式製品仕様（realman-robotics.com/en/products/realbot-humanoid.html）**：
  - 外形寸法：**570 × 465 × 1,680 mm** · 質量：**約 125 kg**
  - 自由度：**21 能動自由度（21 active DoF）**
- **外部参照値（要確認）**：可搬重量 **5 kg**（robotleasen.com 参照）
- **価格**：公開小売価格なし（B2B・研究機関向け個別見積もり）

### ② RealBot-S2 — 20能動自由度・1,700 mm クラスのバランス型

![RealMan Robotics RealBot-S2](https://shenjida.com/assets/img/robots/realman-robotics-realbot-s2-d20dd9ee40-v2-1440.webp)

- **公式製品仕様（realman-robotics.com/en/products/realbot-s2.html）**：
  - 外形寸法：**614 × 552 × 1,700 mm** · 質量：**約 125 kg**
  - 自由度：**20 能動自由度（20 active DoF）**
- **外部参照値（要確認）**：可搬重量 **5 kg**

### ③ RealBot-L2 — 17能動自由度・約 120 kg のシンプル構成機

![RealMan Robotics RealBot-L2](https://shenjida.com/assets/img/robots/realman-robotics-realbot-l2-7045339d2e-v2-1440.webp)

- **公式製品仕様（realman-robotics.com/en/products/realbot-l2.html）**：
  - 外形寸法：**650 × 512 × 1,700 mm** · 質量：**約 120 kg**
  - 自由度：**17 能動自由度（17 active DoF）**
- **外部参照値（要確認）**：可搬重量 **5 kg**

### ④ Dual-Arm Lift — 昇降式双腕モバイルプラットフォーム

![RealMan Robotics Dual-Arm Lift](https://shenjida.com/assets/img/robots/realman-robotics-dual-arm-lift-b25afcfda0-v2-1440.webp)

- **外部参照値（robotleasen.com / レビュー待ち）**：
  - 可搬重量：**5 kg** · 質量：**157 kg** · 移動速度：**1.5 m/s**
- **用途**：棚の上下移動・作業台ピッキング・模倣学習データ収集

### ⑤ Single-Arm Lift — 100 kg 級の昇降式単腕プラットフォーム

![RealMan Robotics Single-Arm Lift](https://shenjida.com/assets/img/robots/realman-robotics-single-arm-lift-03ae0f899e-v2-1440.webp)

- **外部参照値（robotleasen.com / レビュー待ち）**：
  - 可搬重量：**5 kg** · 質量：**100 kg** · 移動速度：**1.0 m/s**
- **用途**：単腕での屋内マニピュレーション・省コストな自律移動操作 PoC

---

## 3. 横断比較表

| モデル | 形態 | 寸法（全高） | 質量 | 自由度 | 主な用途・区分 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RealBot-01** | 車輪型ヒューマノイド | **570×465×1,680 mm** | **約 125 kg** | **21 能動** | 汎用双腕・VLA 研究（公式） |
| **RealBot-S2** | 車輪型ヒューマノイド | **614×552×1,700 mm** | **約 125 kg** | **20 能動** | 産業/サービス実証（公式） |
| **RealBot-L2** | 車輪型ヒューマノイド | **650×512×1,700 mm** | **約 120 kg** | **17 能動** | シンプル構成 PoC（公式） |
| **Dual-Arm Lift** | 双腕昇降モバイル | 要確認 | 157 kg（参照） | 構成別 | 上下作業・データ収集 |
| **Single-Arm Lift** | 単腕昇降モバイル | 要確認 | 100 kg（参照） | 構成別 | 省コスト単腕移動操作 |

---

## 4. 技術的な強みと現実的な制約

### 強み
1. **軽量アーム（RM65 / RM75 / ECO65）の豊富な実績**：アーム本体 **7–8 kg クラスで可搬 5 kg・±0.05 mm（参照値）** という高い重量対可搬比を持つため、双腕化しても重くなりすぎず研究・商用双方で扱いやすいのが強みです。
2. **RealBot の 3 階層（17 / 20 / 21 能動自由度）**：1,680–1,700 mm の人間サイズ作業高さを保ちつつ、必要な自由度・コスト帯に応じて L2 / S2 / 01 を選べます。
3. **「脚なし」ゆえの高安定・即戦力性**：平坦なラボ・商業・工場環境で VLA データ収集や長時間デモを行う際、転倒リスクの低い車輪型は現実的な最適解の一つです。

### 現実的な制約
1. **公開小売価格・即納 EC の不在**：USD / JPY いずれも公式定価は非公開で、B2B 案件ごとの個別見積もりが基本です。
2. **日本国内ヒューマノイド専用チャネル**：2026年12月時点で、当社データベースに **日本国内の RealBot 正規販売・レンタル窓口は登録されていません**。導入時は公式サイトからの直接相談、または国内正規代理店を持つ **Unitree / ROBOTIS / カワダロボティクス（NEXTAGE）** との比較検討が必要です。

---

## 5. よくある質問（FAQ）

**Q1. RealBot-01・S2・L2 の一番わかりやすい違いは？**
質量（約 120–125 kg）と全高（1,680–1,700 mm）は近いレンジですが、**能動自由度** が **RealBot-01（21 軸）＞ S2（20 軸）＞ L2（17 軸）** の順に整理されています。

**Q2. 二足歩行ロボットではなく RealBot を選ぶメリットは？**
屋内の平坦な床面で「物をつかむ・運ぶ・学習データを集める」タスクが主目的なら、転倒リスクが低く **120–125 kg** の安定した台車を持つ RealBot の方が実験効率と安全性で優位です。

**Q3. 日本から RealMan 製品を購入できますか？**
現時点では国内の常設レンタル・正規代理店窓口は DB 上未登録のため、公式サイト（realman-robotics.com）へ直接問い合わせるか、輸入商社経由での見積もり確認を推奨します。

---

データ参考：[Shenjida](https://shenjida.com/)

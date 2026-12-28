---
title: "ROBOTIS（ロボティズ）完全解説 2026：AI Sapiens K1・AI Worker・THORMANG3・OP3・HX5-D20 の公式スペック"
emoji: "🔧"
type: "tech"
topics: ["robotics", "humanoid", "ros2", "dynamixel", "physicalai"]
published: true
---

ROS / ROS 2 開発者なら一度は名前を聞いたことがある韓国の老舗ロボティクス企業 **ROBOTIS（ロボティズ / 로보티즈）**。スマートアクチュエーター **DYNAMIXEL（ダイナミクセル）** や **TurtleBot3** の開発元として世界的な標準を築いてきた同社が、2026 年に向けて **Physical AI / VLA 対応の新型ヒューマノイド・双腕ロボット・20 自由度デクスタラスハンド** へ大きく展開を広げています。

本記事では、**ROBOTIS の検証済み 6 機種（AI Sapiens K1・AI Worker・THORMANG3・OP3・DARwIn-OP・HX5-D20）** をスタジオ画像とともに整理し、公式仕様書で確認済みの実スペック・技術的強みと注意点・よくある質問まで解説します。

---

## 1. 企業プロフィール

| 項目 | 内容 |
| :--- | :--- |
| **企業名** | ROBOTIS（ロボティズ / 로보티즈） |
| **本社** | 韓国・ソウル特別市 |
| **設立** | 1999 年 |
| **コア資産** | **DYNAMIXEL** アクチュエーター / **TurtleBot3** / **OpenMANIPULATOR** |
| **ヒューマノイド系譜** | **DARwIn-OP / OP3 / THORMANG3** → **AI Sapiens K1 / AI Worker** |
| **開発者エコシステム** | ROS / ROS 2・LeRobot 系テレオペ / Physical AI 対応 |

---

## 2. 主要 6 機種ラインナップ（検証済み画像・公式スペック）

> ※ 本記事では、ROBOTIS 公式ドキュメントで確認できた実スペックと報道ベースの参考値を区別して記載しています。

### ① AI Sapiens K1 — 新世代の 35 kg 級ヒューマノイドプラットフォーム

![ROBOTIS AI Sapiens K1 スタジオ画像](https://shenjida.com/assets/img/robots/robotis-ai-sapiens-k1-2450d4fbb3-v2-1440.webp)

**AI Sapiens K1** は、長年培った DYNAMIXEL 技術を結集した 2026 年世代の小型〜中型ヒューマノイドです。

- **公式スペック**: 自由度 **23 軸** / 本体重量 **35 kg**
- **報道参考（同系 AI Sapiens）**: 可搬目安 3 kg（構成別要確認）

---

### ② AI Worker（FFW-SG2）— Physical AI・モバイル操作の中核機

![ROBOTIS AI Worker スタジオ画像](https://shenjida.com/assets/img/robots/robotis-ai-worker-e9226cfd25-v2-1440.webp)

**AI Worker（FFW-SG2 モバイルフォロワー）** は、双腕マニピュレーションと自律移動を組み合わせ、VLA（Vision-Language-Action）学習・テレオペレーション・工場／研究現場での実作業を狙うプラットフォームです。

- **公式スペック（FFW-SG2）**:
  - 可搬重量：**3 kg**
  - 自由度：**25 軸**
  - リーチ：**641 mm**
  - 本体重量：**90 kg**
  - 移動速度：**1.5 m/s**

---

### ③ THORMANG3 — 災害対応・高度研究向け 29 軸ヒューマノイド

![ROBOTIS THORMANG3 スタジオ画像](https://shenjida.com/assets/img/robots/robotis-thormang3-7535974161-v2-1440.webp)

**THORMANG3** は、DARPA Robotics Challenge 等の実績を受け継ぐ **DYNAMIXEL-P 搭載のフルサイズ研究用ヒューマノイド** です。

- **公式スペック**: 自由度 **29 軸（DYNAMIXEL-P リビジョン）**

---

### ④ ROBOTIS OP3 — 世界の大学・RoboCup で使われる定番小型二足

![ROBOTIS OP3 スタジオ画像](https://shenjida.com/assets/img/robots/robotis-op3-2cb8a11bf3-v2-1440.webp)

**ROBOTIS OP3** は、机上で安全に扱えるオープンソース系小型二足ヒューマノイドとして、長年にわたり教育・RoboCup・視覚制御研究のスタンダードを務めています。

- **公式スペック**: 自由度 **20 軸** / 本体重量 **3.5 kg**

---

### ⑤ DARwIn-OP — 小型オープン二足研究の伝説的起点

![ROBOTIS DARwIn-OP スタジオ画像](https://shenjida.com/assets/img/robots/robotis-darwin-op-217f54e157-v2-1440.webp)

**DARwIn-OP** は、オープンなハード・ソフト構成によって世界中の大学ラボに二足歩行研究を広げた歴史的名機です。

- **公式スペック**: 自由度 **20 軸** / 本体重量 **2.9 kg** / 歩行速度 **0.24 m/s** / 稼働 **約 30 分**

---

### ⑥ HX5-D20 — 20 自由度の多指デクスタラスハンド

![ROBOTIS HX5-D20 スタジオ画像](https://shenjida.com/assets/img/robots/robotis-hx5-d20-cc9afbbff6-v2-1440.webp)

**HX5-D20** は、器用な把持やツール操作が求められる Physical AI 研究・ヒューマノイド実装に向けて開発された **20 自由度ハンドモジュール** です。

- **報道参考値**: 自由度 **20**

---

## 3. ROBOTIS 主要 6 機種 比較表

| 機種 | カテゴリ | 自由度 | 重量 | その他公式スペック | 根拠 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AI Sapiens K1** | ヒューマノイド | **23 軸** | **35 kg** | — | 公式 |
| **AI Worker (FFW-SG2)** | モバイル双腕 | **25 軸** | **90 kg** | 可搬 3 kg / リーチ 641 mm / 1.5 m/s | 公式 |
| **THORMANG3** | フルサイズ研究 | **29 軸** | 構成別確認 | DYNAMIXEL-P | 公式 |
| **ROBOTIS OP3** | 小型二足 | **20 軸** | **3.5 kg** | 教育・RoboCup 定番 | 公式 |
| **DARwIn-OP** | 小型二足 | **20 軸** | **2.9 kg** | 0.24 m/s / 約 30 分 | 公式 |
| **HX5-D20** | 多指ハンド | **20（報道）** | 要確認 | 把持・操作モジュール | 報道 |

---

## 4. 技術的強みと現実的な限界

### 強み（Moat）
1. **DYNAMIXEL を核とした圧倒的な部品・ROS 資産**：ロボット本体だけでなく、アクチュエーター・保守部品・ROS 2 パッケージまで自社で握っているため、長期研究での修理・改造の安心感が極めて高いです。
2. **デスクトップ（OP3）から 90 kg モバイル双腕（AI Worker）までの連続性**：基礎教育から本格的な Physical AI / VLA 実験まで同じメーカー思想でステップアップできます。
3. **ハンド（HX5-D20）やリーダー／フォロワーアーム（OMY / OMX）まで完備**：AI データ収集に必要な周辺ハードウェアが一式揃う点は他社にない強みです。

### 現実的な限界・開発者の注意点
1. **新興低価格メーカーとの価格競争**：Unitree G1 のような極端な低価格戦略とは異なり、DYNAMIXEL ベースの高い信頼性・保守性を重視する価格帯になる傾向があります。
2. **最新モデル（AI Sapiens K1 / AI Worker）の納期・国内窓口**：当サイトの日本向け常設代理店 DB にはまだ登録が少なく、研究機関・企業は ROBOTIS 公式窓口や既存ロボット商社経由での納期確認が必要です。

---

## 5. よくある質問（FAQ）

**Q1. 大学の入門演習には OP3 と AI Sapiens K1 のどちらが向いていますか？**  
安全に机上で扱える基礎演習なら **OP3（3.5 kg / 20 軸）**、本格的なヒューマノイド・強化学習・全身制御へ進むなら **AI Sapiens K1（35 kg / 23 軸）** が明確な棲み分けです。

**Q2. Physical AI / VLA のデータ収集に使うならどの組み合わせがおすすめですか？**  
可動式ベースで安定して長時間実験できる **AI Worker（FFW-SG2：25 軸 / 可搬 3 kg / 90 kg）** に、必要に応じて **HX5-D20（20 自由度ハンド）** や同社の **OMY / OMX** アームを組み合わせる構成が注目されています。

**Q3. ROBOTIS の最大の差別化ポイントは何ですか？**  
**「DYNAMIXEL エコシステム × 25 年超のオープン ROS 文化」** です。長期運用時の部品入手性とドキュメントの質は、創業 2〜3 年の新興スタートアップに対する大きな優位性です。

---

## まとめ

ROBOTIS は、**DYNAMIXEL と ROS 2 の老舗としての信頼性** を土台に、2026 年の Physical AI 時代へ向けたフルラインナップ（**AI Sapiens K1・AI Worker・HX5-D20**）を揃えつつあります。

*（※本記事をもって Zenn 日本語技術コラム **フェーズ 1：主要ロボット企業 14 社** がすべて完了しました！）*

データ参考：[Shenjida](https://shenjida.com/)

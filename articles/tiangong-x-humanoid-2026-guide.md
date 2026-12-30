---
title: "X-Humanoid（北京人形機器人創新中心 / 天工）2026年完全ガイド：Tiangong Lite・Pro・Omni・3.0 の公式仕様"
emoji: "🤖"
type: "tech"
topics: ["robotics", "humanoid", "ai", "china", "hardware"]
published: true
---

中国・北京を拠点とする **X-Humanoid（北京人形機器人創新中心 / 国家地方共建具身智能机器人创新中心）** は、汎用ヒューマノイドプラットフォーム **「Tiangong（天工 / Tien Kung）」** シリーズを展開する中核組織です。UBTECH など主要企業・研究機関との連携エコシステムを持ち、**公式 SDK ドキュメント（Lite / Pro）** を公開している点が大きな特徴です。

本記事では、Shenjida の検証済みスタジオ画像 **5点** を用い、**公式マニュアル・製品ページの確定値と外部リファレンス値（要確認）を明確に区別して** 天工シリーズ全体を解説します。

---

## 1. 組織プロフィール

| 項目 | 詳細 |
| :--- | :--- |
| **組織名** | X-Humanoid（北京人形機器人創新中心） |
| **拠点** | 中国・北京市（CN） |
| **主力プラットフォーム** | **Tiangong（天工 Lite / Pro）· Tiangong Omni · Tiangong 3.0（具身天工）· Tianyi 2.0（天轶）** |
| **開発基盤** | 公式 SDK / 二次開発ドキュメント公開（Lite・Pro 各PDF） |
| **公式サイト** | x-humanoid.com |

---

## 2. 主要5アーカイブの検証済み画像と仕様

### ① Tiangong（天工 Lite / Pro — 公式 SDK マニュアル掲載主力機）

![X-Humanoid Tiangong](https://shenjida.com/assets/img/robots/beijing-humanoid-tiangong-ca4b66a1cd-v2-1440.webp)

- **Tiangong Lite（簡易版・公式 SDK.pdf）**：
  - 全高：**1,630 mm（163 cm）** · 正味質量：**43 kg** · 自由度：**20 軸**
- **Tiangong Pro（完整版・公式二次開発ドキュメント）**：
  - 全高：**1,630 mm（163 cm）** · 正味質量：**56 kg** · 自由度：**42 軸**（両多指ハンド含む）
- **価格**：公開小売価格なし（研究機関・法人向け個別相談）

### ② Tiangong Omni（天工 Omni — 135 cm / 39.5 kg のコンパクト多自由度版）

![X-Humanoid Tiangong Omni](https://shenjida.com/assets/img/robots/beijing-humanoid-tiangong-omni-ed94ed9f02-v2-1440.webp)

- **公式製品ページ（x-humanoid.com/detail/omni.html）**：
  - エディション構成：**フラッグシップ版（旗舰版） / 標準版 / ベース版（基础版）**
  - フラッグシップ版仕様：全高 **135 cm（1,350 mm）** · 質量 **39.5 kg** · 自由度 **31 軸**
- **位置づけ**：従来の 163 cm フルサイズ機より一回り小さく、大学・研究ラボで扱いやすい中小型高自由度モデルです。

### ③ Tiangong 3.0（具身天工 — 最新世代フラグシップ）

![X-Humanoid Tiangong 3.0](https://shenjida.com/assets/img/robots/beijing-humanoid-tiangong-3-120930d00e-v2-1440.webp)

- **公式掲載（x-humanoid.com/detail/jstg.html）**：
  - 「具身天工（Tiangong 3.0）」として展開される次世代機。
- **留意点**：詳細スペックは構成・公開タイミングにより更新されるため、最新仕様は公式サイトの直接確認が必要です。

### ④ Tiangong / Tien Kung 2.0（外部リファレンス参照記録）

![Tien Kung 2.0 reference](https://shenjida.com/assets/img/robots/beijing-humanoid-robotics-tiangong-tien-kung-2-0-eee824cd1e-v2-1440.webp)

- **参照値（robotleasen.com / 編集部レビュー待ち）**：全高 **180 cm（1,800 mm）** · 質量 **55 kg**
- **注意点**：公式 SDK 掲載の初代 Tiangong（1,630 mm / 43–56 kg）とは寸法が異なるため、比較時は必ず公式一次資料を基準にしてください。

### ⑤ UBTECH Walker Tienkung（協業エコシステム側の参照モデル）

![UBTECH Walker Tienkung](https://shenjida.com/assets/img/robots/ubtech-robotics-walker-tienkung-825d7ddb73-v2-1440.webp)

- **位置づけ**：UBTECH Robotics の協業ラインとして外部データベースに掲載される参照モデル
- **参照値（要確認）**：全高 **173 cm（1,730 mm）** · 質量 **64 kg** · **20 自由度**
- **補足**：X-Humanoid 本体だけでなく、中国国内の産業・研究パートナーを含めたプラットフォーム展開の象徴となっています。

---

## 3. 横断比較表

| モデル / 構成 | 出典区分 | 全高 | 質量 | 自由度 | 主な特徴 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tiangong Lite** | 公式 SDK | **1,630 mm** | **43 kg** | **20 軸** | 歩行・基本制御開発向け |
| **Tiangong Pro** | 公式 SDK | **1,630 mm** | **56 kg** | **42 軸**（ハンド含） | 双腕＋多指ハンドのフル構成 |
| **Tiangong Omni（旗舰版）** | 公式ページ | **1,350 mm** | **39.5 kg** | **31 軸** | 省スペース・高自由度研究機 |
| **Tiangong 3.0（具身天工）** | 公式ページ | 要確認 | 要確認 | 要確認 | 最新フラッグシップ |
| **Tien Kung 2.0（参照）** | 外部参照 | 1,800 mm | 55 kg | 要確認 | 外部 DB 参照記録 |
| **Walker Tienkung（参照）** | 外部参照 | 1,730 mm | 64 kg | 20 | 協業ライン参照 |

---

## 4. 技術的な強みと現実的な制約

### 強み
1. **公式 SDK マニュアルの明確な構成**：Lite（20 軸 / 43 kg）と Pro（42 軸 / 56 kg）の質量・自由度が一次 PDF で明記されており、比較評価しやすい点が強みです。
2. **「フルサイズ（163 cm）」と「コンパクト（135 cm）」の二軸展開**：**Tiangong Omni（39.5 kg / 31 軸）** の追加により、小規模ラボでの導入現実性が高まっています。
3. **産学連携プラットフォームの拡張性**：単一スタートアップではなく、複数企業・研究機関を巻き込んだ「共通ハードウェア基盤」を目指している点に特色があります（関連機体として **Tianyi 2.0 天轶** も展開）。

### 現実的な制約
1. **公開小売価格の不在**：一般向け EC や明示的な USD / JPY 定価はなく、研究・法人プロジェクト単位の個別見積もりが前提です。
2. **日本国内チャネルの不在**：2026年12月時点で、当社データベースに **日本国内の X-Humanoid（天工）正規販売代理店・レンタル窓口は登録されていません**。日本からの評価・調達は公式サイト経由の直接問い合わせとなります。

---

## 5. よくある質問（FAQ）

**Q1. 研究用途なら Tiangong Lite と Pro のどちらが良い？**
二足歩行・全身バランス制御の検証なら軽量な **Lite（43 kg / 20 軸）**、多指ハンドを使った物体操作や VLA 研究まで見据えるなら **Pro（56 kg / 42 軸）** が基準になります。

**Q2. Tiangong Omni はどんなチームに向いている？**
**全高 135 cm・質量 39.5 kg** で **31 軸** を備えるため、設置スペースや安全管理の制約がある大学・企業ラボに適しています。

**Q3. 日本から天工シリーズを購入・レンタルできますか？**
現時点では日本国内の正規代理店・レンタル窓口は未確認です。公式サイトからの個別相談に加え、国内正規チャネルが整った **Unitree・Booster・ROBOTIS** との比較検討をおすすめします。

---

データ参考：[Shenjida](https://shenjida.com/)

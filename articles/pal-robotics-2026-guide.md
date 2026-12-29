---
title: "PAL Robotics（PAL ロボティクス）2026年完全ガイド：TALOS・KANGAROO・REEM 系譜から TIAGo まで徹底整理"
emoji: "🤖"
type: "tech"
topics: ["robotics", "humanoid", "ros", "europe", "hardware"]
published: true
---

スペイン・バルセロナに本社を置く **PAL Robotics（PAL ロボティクス）** は、2004年の創業から20年以上にわたって欧州の研究機関・大学・産業現場にヒューマノイドおよび移動マニピュレータを供給してきた老舗メーカーです。

近年の中国・米国系スタートアップの台頭以前から、**トルク制御対応の大型研究機「TALOS」・モジュール型二足「KANGAROO」・長年愛される「REEM-C」**、さらに移動マニピュレータ **「TIAGo」** など、ROS / 制御研究で高い信頼を積み上げてきました。

本記事では、Shenjida の検証済みスタジオ画像 **5点** と公式データシート仕様に基づき、PAL Robotics の主要プラットフォームを解説します。

---

## 1. 企業プロフィール

| 項目 | 詳細 |
| :--- | :--- |
| **企業名** | PAL Robotics S.L. |
| **本社** | スペイン・バルセロナ（ES） |
| **主力ヒューマノイド** | **TALOS · KANGAROO PRO（Lite / Standard / Plus）· REEM-C / B / A** |
| **関連プラットフォーム** | **TIAGo / TIAGo Pro / ARI**（車輪型移動マニピュレータ・ソーシャルロボット） |
| **強みの領域** | 大学・国家研究機関向け長期サポート・ROS 親和性・トルク制御研究 |
| **公式サイト** | pal-robotics.com |

---

## 2. 主要5モデルの検証済み画像と公式仕様

### ① TALOS — 欧州の定番・高剛性研究用ヒューマノイド

![PAL Robotics TALOS](https://shenjida.com/assets/img/robots/pal-robotics-talos-dad8d1c268-v2-1440.webp)

- **公式仕様（pal-robotics.com/robot/talos/）**：
  - 全高：**175 cm（1,750 mm）** · 質量：**95 kg**
- **特徴**：欧州の主要ロボティクス研究所で全身バランス制御・トルク制御・マニピュレーション実証に広く採用されてきたフルサイズ研究プラットフォームです。
- **価格**：公開小売価格なし（大学・研究機関向け個別見積もり）

### ② KANGAROO — モジュール型・次世代二足プラットフォーム（2025年 PRO 版展開）

![PAL Robotics KANGAROO](https://shenjida.com/assets/img/robots/pal-robotics-kangaroo-164111912b-v2-1440.webp)

- **公式データシート（2025 KANGAROO PRO Datasheet）**：
  - **PRO Lite**：全高 **1.52 m（1,520 mm）** · 質量 **50 kg**
  - **PRO Standard**：全高 **1.58 m（1,580 mm）** · 質量 **55 kg**
  - **PRO Plus**：全高 **1.58 m（1,580 mm）** · 質量 **60 kg**
- **特徴**：構成を柔軟に選べる次世代二足プラットフォームとして、動的歩行・研究用途の軽量化（50–60 kg帯）と拡張性を両立しています。

### ③ REEM-C — 研究現場で長寿命な二足スタンダード機

![PAL Robotics REEM-C](https://shenjida.com/assets/img/robots/pal-robotics-reem-c-7281735c2b-v2-1440.webp)

- **公式仕様（pal-robotics.com/robot/reem-c/）**：
  - 全高：**165 cm（1,650 mm）** · 質量：**80 kg**
- **特徴**：全身二足歩行と双腕操作・HRI 研究に長く使われてきた象徴的なモデルで、多くの学術論文・実験ベースラインの土台になっています。

### ④ REEM-B — 歴史的な初期フルサイズ二足プロトタイプ

![PAL Robotics REEM-B](https://shenjida.com/assets/img/robots/pal-robotics-reem-b-dc02caa4bd-v2-1440.webp)

- **位置づけ**：PAL Robotics 初期（タイムライン / FAQ 掲載）の歴史的プロトタイプ機
- **意義**：現在の REEM-C・TALOS・KANGAROO へとつながる機構設計・制御ソフトの土台を築いたマイルストーンです。

### ⑤ REEM-A — PAL Robotics ヒューマノイドの原点

![PAL Robotics REEM-A](https://shenjida.com/assets/img/robots/pal-robotics-reem-a-06bf55b5b0-v2-1440.webp)

- **位置づけ**：同社公式タイムラインに記録される初代系統の歴史的二足プロトタイプ
- **意義**：2000年代から欧州発でフルサイズ二足研究を継続してきた開発履歴の象徴です。

---

## 3. 横断比較表（主要車輪型モデル参考含む）

| モデル | 形態 | 全高 | 質量 | 主な特徴・位置づけ |
| :--- | :--- | :--- | :--- | :--- |
| **TALOS** | 大型二足 | **1,750 mm** | **95 kg** | 欧州研究機関の定番・トルク制御研究 |
| **KANGAROO PRO Lite** | 軽量二足 | **1,520 mm** | **50 kg** | 2025年データシート最小構成 |
| **KANGAROO PRO Standard** | 二足 | **1,580 mm** | **55 kg** | 標準研究・拡張プラットフォーム |
| **KANGAROO PRO Plus** | 二足 | **1,580 mm** | **60 kg** | 上位構成 |
| **REEM-C** | 二足 | **1,650 mm** | **80 kg** | 学術実績豊富な研究機 |
| **TIAGo（参考）** | 車輪＋単腕 | **1,450 mm** | **70 kg** | **7軸腕可搬 3 kg・稼働 4.5 h（270 分）・1.5 m/s** |
| **ARI（参考）** | 車輪ソーシャル | **1,650 mm** | 要確認 | 対話・案内・HRI 向け |

---

## 4. 技術的な強みと現実的な制約

### 強み
1. **20年近い欧州アカデミア実績**：REEM-A → B → C → TALOS → KANGAROO と世代を重ねた蓄積があり、論文再現性や長期保守を重視する大学ラボに強みがあります。
2. **KANGAROO PRO の軽量化（50–60 kg帯）**：95 kg 級の TALOS や 80 kg 級の REEM-C と比較し、取り回しや動的運動検証のハードルが下がっています。
3. **車輪型ラインナップ（TIAGo / ARI）との補完性**：平坦路での長時間運用（TIAGo 公式 4.5 時間）や対話実験を同じエコシステム内で組み合わせられます。

### 現実的な制約
1. **公開価格なし・高価格帯の個別見積もり**：USD / JPY いずれも定価は非公開で、低価格中華系二足機（Unitree G1 等）とは価格レンジが大きく異なります。
2. **日本国内チャネルの不在**：2026年12月時点で、当社データベースに **日本国内の PAL Robotics 正規販売代理店・レンタル窓口は登録されていません**。日本からの導入・保守はバルセロナ本社への直接相談または研究機関向け輸入商社経由となります。

---

## 5. よくある質問（FAQ）

**Q1. 研究用二足機として TALOS と KANGAROO PRO はどう使い分ける？**
重量 **95 kg** の **TALOS** は実績豊富な高剛性リファレンス機、**50–60 kg** の **KANGAROO PRO（Lite / Standard / Plus）** は構成の柔軟性と軽量化を重視した最新プラットフォームです。

**Q2. 二足歩行が必須ではないラボではどれを選ぶべき？**
屋内平坦環境での自律移動・物体操作・VLA 検証なら、**可搬 3 kg・連続稼働 270 分（4.5 h）** が公式記載されている車輪型の **TIAGo** が実用的です。

**Q3. 日本国内から購入や技術サポートは受けられますか？**
現時点では日本国内の正規代理店は未確認です。欧州本社への直接問い合わせ、または国内代理店網が整備された **Unitree・Booster・ROBOTIS** 等との比較検討をおすすめします。

---

データ参考：[Shenjida](https://shenjida.com/)

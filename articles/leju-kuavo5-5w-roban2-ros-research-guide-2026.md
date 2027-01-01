---
title: "Leju Kuavo 5 / 5-W / Roban2 ROS制御・研究導入ガイド 2026：Roban2 4段階構成(最大45軸/Orin NX)と車輪6時間稼働5-Wの使い分け"
emoji: "🧩"
type: "tech"
topics: ["robotics", "humanoid", "ros", "leju", "physicalai"]
published: true
---

中国のヒューマノイドメーカーのなかでも、大学や研究機関のエンジニアにとって「購入前に構成・センサー・ROS 制御構造を把握しやすい」ことで際立っているのが **Leju Robotics（楽聚機器人）** の **Kuavo（クアヴォ）＆ Roban2** シリーズです。

公式の ROS 制御リポジトリ・ドキュメント（`kuavo-ros-control`）では、**124 cm・39 kg・ホットスワップ対応の小型研究機「Roban2 2.2」の 4 エディション（23 / 25 / 45 軸）** から、**173 cm フルサイズ二足「Kuavo 5」**、さらに **連続稼働 6 時間以上・片腕 5 kg 可搬の車輪双腕「Kuavo 5-W」** までがエディション単位で明快に整理されています。本記事では、検証済みスタジオ画像 6 枚（**Kuavo 5 ×2・Kuavo 5-W・KUAVO 4Pro・Roban2** と国内定番競合 **Unitree G1 EDU**）をもとに、研究室・現場それぞれの導入判断軸を整理します。

---

## 1. Roban2（2.2 系 4 エディション）完全比較表

大学ラボが最初に注目すべき **Roban2 2.2** は、**1,240 × 430 × 160（±20）mm・質量 39 ± 4 kg・腕スパン 1,160 mm・片腕可搬 ≥ 1 kg・ホットスワップバッテリー・USB-A / USB-C** という共通シャシーの上に、予算と研究テーマに応じた 4 段階構成が用意されています。

| エディション | 総自由度 | 片腕 / 片脚構成 | 手先（ツール） | 演算ユニット | センサー特徴 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Agile Edition** | **23 軸** | 腕 4 / 脚 6 | 電動エンドエフェクタ非同梱 | **RK3588** ベース | 基本構成 |
| **Advanced A** | **23 軸** | 腕 4 / 脚 6 | グリッパー・多指ハンド非同梱 | **RK3588 ＋ NVIDIA Orin NX（117 TOPS）** | **Orbbec Gemini 335 深度 ＋ Livox MID-360S LiDAR** |
| **Advanced B** | **25 軸** | 腕 5（グリッパー含）/ 脚 6 | **電動グリッパー標準** | **RK3588 ＋ Orin NX（117 TOPS）** | Gemini 335 ＋ Livox MID-360S |
| **Advanced C** | **45 軸** | 腕 15（多指ハンド含）/ 脚 6 | **多指デクスタラスハンド標準** | **RK3588 ＋ Orin NX（117 TOPS）** | Gemini 335 ＋ Livox MID-360S |

> ※ 上記は `robots.json` 収録の Leju Robotics 公式ドキュメント（`official`）に基づきます。

---

## 2. Kuavo 系譜＆国内定番競合 6 視点チェック（検証済み 6 画像）

### ① Kuavo 5（Advanced Edition）— 173 cm・63.5 kg・29 軸（本体）のフルサイズ二足

![Leju Robotics Kuavo 5 スタジオ画像](https://shenjida.com/assets/img/robots/leju-robotics-kuavo-5-7a572b9ae2-v2-1440.webp)

**Kuavo 5 Advanced Edition** は、公式マニュアルで **全高 1,730 mm・質量 63.5 kg・片腕物理長 790 mm・本体 29 軸（片腕 7 軸・片脚 6 軸、エンドエフェクタ除く）** が記載されているフルサイズ二足研究機です。**Gemini-335L 深度カメラ・Livox MID-360 LiDAR・6 マイクアレイ** を搭載し、歩行 **0.4 m/s**（走行は別記 **5 km/h**）・**6 Ah / 60 V 動作電源（充電 ≤ 1.5 時間）** 構成となっています。

---

### ② Kuavo 5（構造・センサー詳細）— 運用前に確認すべきマニュアル表記

![Leju Robotics Kuavo 5 別アングル画像](https://shenjida.com/assets/img/robots/leju-robotics-kuavo-5-109379c33d-v2-1080.webp)

本体には非常停止ボタンや低バッテリー音声警告（メーカー説明機能・現場安全認証とは別）が備わっています。なお一部マニュアル原文で歩行稼働時間が `1 min` と誤記と思しき単位のまま残っている箇所があるため、発注前には必ず実負荷時の連続稼働分数を公式見積仕様書で確認することが重要です。

---

### ③ Kuavo 5-W — 245 kg・片腕 5 kg・連続 6 時間以上の車輪双腕工場機

![Leju Robotics Kuavo 5-W スタジオ画像](https://shenjida.com/assets/img/robots/leju-robotics-kuavo-5-w-368b3cf528-v2-1440.webp)

工場・物流の実運用を見据えた車輪双腕版 **Kuavo 5-W** は、二足機とは次元が異なる長時間連続稼働を公式マニュアルに掲げています。

- **標準車輪双腕（公式）**：**2,200 × 710 × 710 mm・245 kg・片腕 7 軸・片腕最大可搬 5 kg・最大 1.5 m/s・登坂 8°・連続稼働 ≥ 6 時間（充電 2 時間、手動/自動充電対応）・ビジョン×2＋2D LiDAR SLAM**
- **Advanced Edition（ベータマニュアル記載）**：全高 **2,100 mm・200 kg・36 軸・GENE-MTH6＋NVIDIA Orin NX・ステレオカメラ＋MID-360 LiDAR＋IMU・手動バッテリー交換対応**

---

### ④ KUAVO 4Pro — 短腕（626 mm）/ 長腕（790 mm）を選べた先行研究標準

![Leju Robotics KUAVO 4Pro スタジオ画像](https://shenjida.com/assets/img/robots/leju-robotics-kuavo-4pro-a25ee7fbea-v2-1440.webp)

先行世代の **KUAVO 4Pro**（旧マニュアル公式：**1,660 mm・55 kg・腕 7×2 / 脚 6×2・RealSense D435＋MID-360 LiDAR**）は、作業半径に応じて **ショートアーム（626 mm）** と **ロングアーム（790 mm）** を選択できる研究設計で多くの論文・大学プロジェクトに導入されました。

---

### ⑤ Roban2 — 39 kg・ホットスワップ・Orin NX 117 TOPS のラボ本命

![Leju Robotics Roban2 スタジオ画像](https://shenjida.com/assets/img/robots/leju-robotics-roban2-ef32f3e997-v2-1440.webp)

2026 年の研究導入で最も現実的なのが **Roban2 2.2** です。39 kg 級で吊り下げ安全管理が容易なうえ、**ホットスワップバッテリー**によって実験を止めずにデータ収集を続けられます。さらに **Advanced B（25 軸グリッパー付）** や **Advanced C（45 軸多指ハンド付）** を選べば、最初から **NVIDIA Orin NX（117 TOPS）＋ Gemini 335 ＋ Livox MID-360S** が揃った状態で VLA / 模倣学習へ直行できます。

---

### ⑥ 国内研究定番との直接比較：Unitree G1 EDU

![Unitree G1 EDU スタジオ画像](https://shenjida.com/assets/img/robots/unitree-g1-edu-684e1a99a5-v2-1440.webp)

**Roban2（124 cm・39 kg・最大 45 軸）** の最大の比較対象は、日本国内に正規代理店・短期レンタル網が整備された **Unitree G1 EDU（132 cm・約 35 kg・23〜43 軸・国内実売参考 約 600 万円〜）** です。国内サポートとオープン実装の多さでは G1 EDU が先行する一方、**Roban2 Advanced 系は Orin NX 117 TOPS・Livox MID-360S・ホットスワップ・`kuavo-ros-control` の体系的 ROS 構成** がまとまっている点に独自の強みがあります。

---

## 3. 用途別：Kuavo 5 / 5-W / Roban2 / 国内競合 選定マトリクス

| ユースケース | 最適モデル | 選定のポイント |
| :--- | :--- | :--- |
| **大学ラボの VLA・多指操作・RL 研究** | **Roban2 Advanced B / C** | 39 kg・**ホットスワップ**・**Orin NX 117 TOPS**・25 軸 / 45 軸選択可 |
| **成人スケール（173 cm）の全身制御研究** | **Kuavo 5 Advanced** | 63.5 kg・片腕 790 mm・7 軸腕×2・MID-360 LiDAR |
| **工場・倉庫の連続稼働マニピュレーション** | **Kuavo 5-W** | 車輪ベース **≥ 6 時間連続稼働**・片腕 5 kg・自動充電 |
| **日本国内で日本語保守・短期レンタル必須** | **Unitree G1 EDU / LimX TRON 1 等** | 国内正規代理店（GMO AI＆ロボティクス / TechShare / ロボットバンク等）が稼働中 |

---

## 4. 日本導入における現実的な注意点

- **日本国内の常設代理店・固定円建て定価は未整備**：2026 年末〜2027 年初時点で、当社日本市場 DB に Leju Robotics の常設正規代理店や短期レンタル窓口は登録されていません。導入は Leju 公式窓口との直接見積り（輸入・通関・消費税 10%・無線技適確認・予備バッテリーと修理返送条件の合意）が前提となります。
- **導入前に `kuavo-ros-control` を事前検証する**：Leju の強みは ROS 制御ドキュメントの公開度にあるため、見積り依頼前にまず公開ドキュメントと自社の ROS / Ubuntu バージョン・シミュレーション環境（MuJoCo / Isaac 系）との相性を確認しておくと手戻りを防げます。

---

## 5. よくある質問（FAQ）

**Q1. Roban2 の Agile Edition と Advanced A/B/C はどう選べばよいですか？**
**Agile Edition（23 軸・RK3588 のみ）** は基本的な二足制御・教育向けです。カメラ・LiDAR を使った自律認識や VLA / 模倣学習を行うなら、**NVIDIA Orin NX（117 TOPS）＋ Orbbec Gemini 335 ＋ Livox MID-360S** が揃う **Advanced B（25 軸グリッパー付）または C（45 軸多指ハンド付）** が実質的な標準になります。

**Q2. Kuavo 5 と Kuavo 5-W はどちらが工場導入に向いていますか？**
平坦な床面で長時間作業を回すなら、**連続稼働 6 時間以上・片腕 5 kg 可搬・自動充電対応** が公式明記されている車輪型の **Kuavo 5-W** が圧倒的に実用的です。

**Q3. Kuavo / Roban2 の公開価格はありますか？**
一般向けの固定小売価格はなく、エディション・ハンド構成・サポート内容に応じた大学・法人向け個別見積りとなります。

---

## まとめ

Leju Robotics の **Roban2（23〜45 軸・Orin NX・ホットスワップ）・Kuavo 5（173 cm フルサイズ）・Kuavo 5-W（車輪 ≥ 6 時間稼働）** は、`kuavo-ros-control` というオープンな ROS 文化に裏打ちされた堅実な研究・産業ラインナップです。日本の大学や企業ラボが「Unitree 以外の ROS 親和プラットフォーム」を評価する際、構成の透明性と拡張性で必ず比較リストに入れておきたい 1 社と言えます。

データ参考：[Shenjida](https://shenjida.com/)

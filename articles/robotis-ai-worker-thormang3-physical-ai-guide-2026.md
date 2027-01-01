---
title: "ROBOTIS AI Worker / AI Sapiens K1 / THORMANG3 徹底解説 2026：2,040Whスワーブ双腕・AGX Orin 32GB・DYNAMIXEL-Q 23軸のPhysical AI開発全貌"
emoji: "⚙️"
type: "tech"
topics: ["robotics", "humanoid", "ros2", "robotis", "physicalai"]
published: true
---

DYNAMIXEL アクチュエーターと TurtleBot3 で世界中の ROS / ROS 2 研究室の標準インフラを築いた韓国 **ROBOTIS（ロボティズ）**。その同社が 2025〜2026 年の Physical AI / 模倣学習時代に真正面から投入した 2 大開発プラットフォームが、**車輪双腕モバイルフォロワー「AI Worker（FFW-SG2 / FFW-BG2）」** と **DYNAMIXEL-Q 採用の 35 kg 級二足「AI Sapiens K1」** です。

さらに歴史的オープン研究機 **THORMANG3（DYNAMIXEL-P・29 軸）** やリーダー／フォロワーアーム **OMX / OMY**、20 自由度ハンド **HX5-D20** まで組み合わせられる垂直エコシステムは、新興スタートアップにはない圧倒的な開発継続性を備えています。本記事では、検証済みスタジオ画像 6 枚（**AI Worker・FFW-SG2・AI Sapiens K1・THORMANG3・HX5-D20** と国内定番競合 **Unitree G1 EDU**）を使い、公式ハード仕様と日本からの導入ポイントを徹底解剖します。

---

## 1. AI Worker（SG2 / BG2）・AI Sapiens K1・THORMANG3 公式スペック一覧

| 項目 | AI Worker FFW-SG2（移動型） | AI Worker FFW-BG2（固定型） | AI Sapiens K1（二足） | THORMANG3（DYNAMIXEL-P） |
| :--- | :--- | :--- | :--- | :--- |
| **形態** | **スワーブドライブ車輪＋双腕** | 固定台座＋双腕（韓国向け記載） | フルボディ二足開発機 | フルサイズ研究用二足 |
| **外形 / 全高** | **604 × 602 × 1,623 mm** | **604 × 564 × 1,607 mm** | **1,355 mm** | **1,375 mm** |
| **本体質量** | **90 kg** | **85 kg** | **35 kg** | 42 kg 表記（物理モデル 41.6 kg） |
| **自由度（DoF）** | **25 軸**（移動 6 軸含む・片腕 7 軸） | **19 軸**（片腕 7 軸・移動なし） | **23 軸**（脚 6×2・腕 5×2・腰 1） | **29 軸** |
| **リーチ / 可搬** | 肩〜手首 **641 mm**<br>片腕定格 **3 kg**（両腕 **6 kg**）<br>片腕ピーク **5 kg**（両腕 **10 kg**） | 同左（定格 3 kg / ピーク 5 kg） | 報道参考：3 kg（構成別確認） | 研究用途向け個別構成 |
| **アクチュエーター / 電源** | **25 V / 80 Ah（2,040 Wh）**<br>移動速度 **1.5 m/s** | 固定電源系（公式確認） | **DYNAMIXEL-Q QDD**<br>（QC060×12 ＋ QC080×11） | **DYNAMIXEL-P** リビジョン |
| **演算 / センサー** | **NVIDIA Jetson AGX Orin 32 GB**<br>RGB-D×3・2D LiDAR×2・IMU | **NVIDIA Jetson AGX Orin 32 GB**<br>RGB-D×3 | 全身ロコモーション＆Sim2Real ワークフロー | オープンソース制御スタック |
| **ソフト / 手先** | **ROS 2 / Python / C++ / Web UI**<br>標準 **RH-P12-RN** グリッパー | 同左（多指ハンドは開発中表記） | ROS 2 親和エコシステム | e-Manual 公開（現在ストア在庫切れ表記） |

> ※ 上記は `robots.json` 収録の ROBOTIS 公式ハードウェアガイド・製品ドキュメント（`official`）に基づいています。

---

## 2. Physical AI 開発機 5 選と国内定番競合（検証済み 6 画像）

### ① AI Worker — 2,040 Wh 大容量電池 × AGX Orin 32 GB の本気仕様

![ROBOTIS AI Worker スタジオ画像](https://shenjida.com/assets/img/robots/robotis-ai-worker-e9226cfd25-v2-1440.webp)

**AI Worker** は「研究室のテレオペや工場の軽作業を 1 日中安定して回す」ための実務パラメータが際立っています。とくに **25 V / 80 Ah（2,040 Wh）** という大容量バッテリーパックと **NVIDIA Jetson AGX Orin 32 GB** の標準搭載は、一般的な二足機（0.5〜1.0 kWh クラス）の 2 倍以上のエネルギー余裕をもたらします。

---

### ② AI Worker FFW-SG2 — スワーブドライブ台車＋片腕 7 軸（定格 3 kg / ピーク 5 kg）

![ROBOTIS AI Worker FFW-SG2 スタジオ画像](https://shenjida.com/assets/img/robots/robotis-ai-worker-ffw-sg2-be176cfcb4-v2-1440.webp)

モバイル構成の **FFW-SG2**（**90 kg・25 軸・最高 1.5 m/s**）は、スワーブドライブ（全方向操舵駆動）台車に **RGB-D カメラ 3 基・2D LiDAR 2 基・IMU** を統合し、肩〜手首 **641 mm** の 7 軸双腕と **RH-P12-RN** グリッパーを載せています。**ROS 2 / Python / C++ / Web UI** まで標準対応しており、移動を必要としないラボ向けには 85 kg・19 軸の固定型 **FFW-BG2** も用意されています。

---

### ③ AI Sapiens K1 — DYNAMIXEL-Q QDD 23 基を積んだ 35 kg 級二足開発機

![ROBOTIS AI Sapiens K1 スタジオ画像](https://shenjida.com/assets/img/robots/robotis-ai-sapiens-k1-2450d4fbb3-v2-1440.webp)

二足歩行・強化学習（RL）研究の本命となる **AI Sapiens K1** は、公式ハードウェアガイドで **全高 1,355 mm・質量 35 kg・23 軸（脚 6×2・腕 5×2・腰ヨー 1）** が明記されています。心臓部には ROBOTIS の準ダイレクトドライブ型新アクチュエーター **DYNAMIXEL-Q QDD（QC060 × 12 基 ＋ QC080 × 11 基）** を採用し、全身ロコモーションと Sim2Real 開発ワークフローを公式に展開しています。

---

### ④ THORMANG3 — e-Manual で設計思想を学べる 29 軸オープン二足の先駆者

![ROBOTIS THORMANG3 スタジオ画像](https://shenjida.com/assets/img/robots/robotis-thormang3-7535974161-v2-1440.webp)

**THORMANG3（DYNAMIXEL-P リビジョン）** は、全高 **1,375 mm・29 軸** のフルサイズ研究用オープンヒューマノイドとして世界中の大学に採用されてきました。現在公式ストアでは在庫切れ（out of stock）表記となっており、新規導入の主役は後継の **AI Sapiens K1** や **AI Worker** へ完全に移行しています。

---

### ⑤ HX5-D20（＆ リーダー/フォロワー OMX・OMY）— テレオペ収集を支える周辺資産

![ROBOTIS HX5-D20 多指ハンド画像](https://shenjida.com/assets/img/robots/robotis-hx5-d20-cc9afbbff6-v2-1440.webp)

ROBOTIS の本当の強みは本体だけにとどまりません。20 自由度デクスタラスハンド **HX5-D20（報道 20 軸）** に加え、模倣学習用の卓上リーダー/フォロワーアーム **OMX（5 軸・0.56 kg・USB-C・ROS 2）** や産業クラス **OMY（6 軸・3 kg・580 mm・±0.05 mm・DYNAMIXEL-Y・OMY-L100 リーダー付属キット）** まで揃うため、低コストな卓上実験から AI Worker の実機投入まで一気通貫でデータ収集パイプラインを構築できます。

---

### ⑥ 日本ラボの定番比較：Unitree G1 EDU — 同じ 35 kg 級での真っ向勝負

![Unitree G1 EDU スタジオ画像](https://shenjida.com/assets/img/robots/unitree-g1-edu-684e1a99a5-v2-1440.webp)

**AI Sapiens K1（1,355 mm・35 kg・23 軸）** を検討する際、必ず並ぶのが **Unitree G1 EDU（1,320 mm・約 35 kg・23〜43 軸・国内実売参考 約 600 万円〜）** です。コミュニティの巨大さと日本国内レンタル網（GMO AI＆ロボティクス / TechShare / ClearAI 等）では Unitree が圧倒的ですが、**DYNAMIXEL 単体での保守・交換文化と 25 年超の ROS / e-Manual ドキュメント資産** では ROBOTIS に根強い支持があります。

---

## 3. Physical AI 研究チーム向け：選定ガイド

| 研究テーマ | おすすめ ROBOTIS 構成 | 比較すべき他社ベンチマーク |
| :--- | :--- | :--- |
| **VLA・双腕モバイル操作・長時間データ収集** | **AI Worker (FFW-SG2)**（2,040 Wh・AGX Orin 32 GB・ROS 2） | Rainbow RB-Y1 / AgiBot A2-W / PAL TIAGo Pro |
| **卓上からの低コスト模倣学習立ち上げ** | **OMX / OMY**（リーダー＆フォロワー・ROS 2） | Dobot Atom D（Education / VR キット） |
| **35 kg 級の二足歩行・Sim2Real 研究** | **AI Sapiens K1**（DYNAMIXEL-Q QDD 23 基・35 kg） | Unitree G1 EDU / Neura 4NE1 Mini / Booster K1 |

---

## 4. 日本導入時の強みと現実的な確認事項

- **強み**：アクチュエーター（DYNAMIXEL）単位で修理・差し替えが効く設計思想と、英語で体系化された公式 e-Manual・ROS 2 パッケージの信頼性。
- **日本での調達確認点**：従来製品（DYNAMIXEL 単体や TurtleBot3・OP3）は日本の教育・研究商社でも広く流通していますが、最新の **AI Worker（FFW-SG2）** および **AI Sapiens K1** については、2026 年末〜2027 年初時点で当社 DB 上に専用の常設レンタル網や固定円建て定価が未整備です（固定型 FFW-BG2 には韓国国内向け注記あり）。導入時は ROBOTIS 公式窓口や既存取引のある国内研究商社へ、**日本仕様（電源・無線技適・消費税 10% 込み見積り・保守部品リードタイム）** を個別確認するのが確実です。

---

## 5. よくある質問（FAQ）

**Q1. AI Worker FFW-SG2 と FFW-BG2 の違いは何ですか？**
**FFW-SG2（90 kg・25 軸）** はスワーブドライブ移動台車＋2D LiDAR×2＋2,040 Wh バッテリーを備えた**移動型フォロワー**、**FFW-BG2（85 kg・19 軸）** は移動軸を省いた**固定台座型フォロワー**です。7 軸双腕（定格 3 kg / ピーク 5 kg）・AGX Orin 32 GB・RGB-D×3 は共通です。

**Q2. 今から THORMANG3 を新規購入できますか？**
公式ストアでは在庫切れ（out of stock）表記となっており、2026 年以降に ROBOTIS で新規に二足ヒューマノイド研究を始める場合は、QDD アクチュエーター世代の **AI Sapiens K1（35 kg・23 軸）** を検討するのが現実的です。

**Q3. AI Worker のバッテリー 2,040 Wh はどれくらいの意味がありますか？**
一般的な小型二足機（約 450〜950 Wh）の 2〜4 倍にあたる大容量です。車輪ベースの高い電力効率と相まって、ラボでの長時間 VLA データ収集や連続デモにおける充電待ちストレスを大幅に減らせます。

---

## まとめ

ROBOTIS の **AI Worker（FFW-SG2）** と **AI Sapiens K1** は、25 年以上にわたり世界中の ROS 開発者を支えてきた DYNAMIXEL 文化を、**2,040 Wh＋AGX Orin 32 GB＋DYNAMIXEL-Q QDD＋OMX/OMY テレオペ** という現代の Physical AI 仕様へ完全にアップデートした意欲作です。新興メーカーのスペック競争だけでなく、5 年単位で壊さず・直しながら研究を続けられる基盤を求めるチームにとって、見逃せない選択肢となっています。

データ参考：[Shenjida](https://shenjida.com/)

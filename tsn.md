# Time-Sensitive Networking (TSN) 関連規格・最新版および公式URL一覧

## 結論（BLUF）

ご提示いただいた11個の規格（旧AVB世代〜初期TSN追補規格）は、**11件すべてが現在「改訂版への置き換え」または「最新の親規格への統合（ロールアップ）」**が完了しています。

* **IEEE 802.1Q系の6規格**（Qav, Qbv, Qbu, Qcr, Qci, Qch）は、すべて **`IEEE 802.1Q-2022`** に統合済みです。
* **IEEE 802.1AS-2011 / 802.1AS-Rev** は、2020年版を経て最新の **`IEEE 802.1AS-2025`** へ改訂済みです。
* **IEEE 1722-2011** は、2016年版を経て最新の **`IEEE 1722-2025`**（2026年4月発行）へ改訂済みです。
* **IEEE 802.1BA** は **`IEEE 802.1BA-2021`** へ改訂済み、**IEEE 802.1CB-2017** は最新正誤表 **`IEEE 802.1CB-2017/Cor 1-2026`** が発行されています。

---

## 2段階の検証チェック結果

取りこぼしや古いURLの混入を防ぐため、以下の2つの観点で全11規格をクロスチェックしました。

1. **チェック1：【旧規格番号からの系譜・統合先トレース】**
   * 2009〜2017年制定の各追補規格（Amendment）が、その後の改訂（802.1Q-2018 → 802.1Q-2022、802.1AS-2020 → 802.1AS-2025、1722-2016 → 1722-2025）で廃止・統合された履歴を1件ずつ確認しました。
2. **チェック2：【IEEE SA 公式カタログのActiveステータス・URL照合】**
   * 統合・改訂先の規格が現在「Active Standard」として有効か、2026年発行の最新改訂版・正誤表（1722-2025、802.1AS-2025、802.1CB-2017/Cor 1-2026 等）が存在しないかを確認し、公式URLを照合しました。

---

## ご指定11規格の最新版・統合先および公式URL一覧

| 指定された規格（旧称） | 現在のステータス | 参照すべき最新規格書 | 概要・最新版の補足 | IEEE SA 公式URL（最新版） |
| :--- | :--- | :--- | :--- | :--- |
| **IEEE 802.1BA** (The AVB Profile) | 改訂済み | **IEEE 802.1BA-2021** | Audio Video Bridging (AVB) Systems（AVB/TSNプロファイル改訂版） | https://standards.ieee.org/ieee/802.1BA/10547/ |
| **IEEE 1722-2011** (Media Transport Protocol) | 改訂済み (2016→2025) | **IEEE 1722-2025** | Transport Protocol for Time-Sensitive Applications（2026年4月発行の最新版） | https://standards.ieee.org/ieee/1722/11685/ |
| **IEEE 802.1AS-2011** (gPTP) | 改訂済み (2020→2025) | **IEEE 802.1AS-2025** | Timing and Synchronization (gPTP：2025年12月発行の最新ベース版) | https://standards.ieee.org/ieee/802.1AS/11968/ |
| **IEEE 802.1AS-Rev** (gPTP拡張・冗長化) | 完了・改訂済み | **IEEE 802.1AS-2025** | AS-Revは `802.1AS-2020` として発行後、現在は `802.1AS-2025` に更新済み | https://standards.ieee.org/ieee/802.1AS/11968/ |
| **IEEE 802.1Qav-2009** (Credit Based Shaper) | 親規格へ統合済み | **IEEE 802.1Q-2022** | Bridges and Bridged Networks（Clause 8.6.8 / Clause 34 等にCBSを統合） | https://standards.ieee.org/standard/802_1Q-2022.html |
| **IEEE 802.1Qbv-2015** (Time Aware Shaper) | 親規格へ統合済み | **IEEE 802.1Q-2022** | Bridges and Bridged Networks（Clause 8.6.8.4 等にTAS時分割制御を統合） | https://standards.ieee.org/standard/802_1Q-2022.html |
| **IEEE 802.1Qbu-2016** (Frame Pre-emption) | 親規格へ統合済み | **IEEE 802.1Q-2022** | Bridges and Bridged Networks（Clause 6.7.2 等にブリッジ側プリエンプションを統合） | https://standards.ieee.org/standard/802_1Q-2022.html |
| *(併記)* **IEEE 802.3br** (MAC層プリエンプション) | 親規格へ統合済み | **IEEE 802.3-2022** | Ethernet（Clause 99 MAC Mergeサブレイヤとして802.3本体に統合） | https://standards.ieee.org/ieee/802.3/10422/ |
| **IEEE 802.1Qcr** (Asynchronous Traffic Shaping) | 親規格へ統合済み | **IEEE 802.1Q-2022** | `802.1Qcr-2020` として発行後、802.1Q-2022本体にATS非同期シェーピングを統合 | https://standards.ieee.org/standard/802_1Q-2022.html |
| **IEEE 802.1Qci-2017** (Stream Filtering & Policing) | 親規格へ統合済み | **IEEE 802.1Q-2022** | Bridges and Bridged Networks（Clause 8.6.5.1 等にPSFPフィルタリングを統合） | https://standards.ieee.org/standard/802_1Q-2022.html |
| **IEEE 802.1Qch-2017** (Cyclic Queuing & Forwarding) | 親規格へ統合済み | **IEEE 802.1Q-2022** | Bridges and Bridged Networks（Annex T 等にCQF周期キューイングを統合） | https://standards.ieee.org/standard/802_1Q-2022.html |
| **IEEE 802.1CB-2017** (FRER) | 現行ベース規格（正誤表あり） | **IEEE 802.1CB-2017** (+ Cor 1-2026) | 本体URLは下記。2026年4月発行の正誤表 `Cor 1-2026` も併せて参照推奨 | https://standards.ieee.org/ieee/802.1CB/5703/ |

* **IEEE 802.1CB-2017/Cor 1-2026**（最新正誤表）のURL: https://standards.ieee.org/ieee/802.1CB-2017_Cor_1/11528/

---

## 実務上のポイント（資料集めを最小化するコツ）

* **実質的に集めるべきドキュメントは5系統（計6本）だけ**です。上記11規格の要件をすべて網羅する場合、以下を取得すれば重複なく最新版が揃います。
  1. **IEEE 802.1Q-2022**（Qav, Qbv, Qbu, Qcr, Qci, Qch のすべてを内包）
  2. **IEEE 802.3-2022**（802.3br のフレームプリエンプションMAC層仕様を内包）
  3. **IEEE 802.1AS-2025**（802.1AS-2011 および AS-Rev の最新後継）
  4. **IEEE 802.1CB-2017** ＋ **Cor 1-2026**（FRER冗長化）
  5. **IEEE 802.1BA-2021** および **IEEE 1722-2025**（AVBプロファイルとL2メディア転送プロトコル）
* **無償入手について**: `802.1Q-2022`、`802.3-2022`、`802.1CB-2017`、`802.1BA-2021` は **IEEE GET Program**（ https://ieeexplore.ieee.org/browse/standards/get-program/page/series?id=68 ）から無料でPDFをダウンロードできます。直近発行の `802.1AS-2025` と `1722-2025` は発行後間もないため、GET Program対象外（有料購入または前版 `802.1AS-2020` の無償版を参照）となっている点にご注意ください。
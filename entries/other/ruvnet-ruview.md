---
name: "RuView"
genre: "other"
url: "https://github.com/ruvnet/RuView"
repo: "ruvnet/RuView"
flags: ["unverified"]
risk_notes: "統合RFワールドモデルの精度は、実データでの検証まで合成データによるものとREADMEに記載されています。その他のセンシング効果もREADMEの説明であり、独立した実測結果は確認していません。"
stars: 105144
forks: 13641
open_issues: 644
size_kb: 429573
language: "Rust"
created: "2025-06-07"
updated: "2026-11-25"
archived: false
license: "MIT"
commits_30d: 71
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2119818419063402560"]
fetched_at: "2026-11-25T16:47:22.726857+00:00"
---

# RuView

> 出典の確認日時: 2026-11-25 16:46 UTC ～ 2026-11-25 16:47 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、WiFi Channel State Information (CSI) を使い、在室・移動、呼吸・心拍、活動、睡眠などをセンシングするプラットフォームと説明されています。ESP32センサー、Home Assistant向けMQTT連携、Apple Home向けブリッジなども案内されています。これらはREADMEに記載された機能説明です。

## 目的・背景

- WiFi電波が人の移動や呼吸などで変化することを利用し、カメラやウェアラブルを使わない空間センシングを目指すとREADMEに記載されています。

## 依存関係

- READMEはCSI取得用の低価格ESP32センサーを説明し、Home Assistant連携ではMQTT publisherに言及しています。具体的な全依存関係や必須構成は、提示されたREADME部分だけでは確認できません。

## 実行条件

- READMEには、Home Assistantへの導入例として `--mqtt` フラグが示されています。ESP32ノードを使う例や、モデル記録・学習・ロードの案内もあります。完全なセットアップ条件はREADME内のユーザーガイドとハードウェア資料を参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからユーザーガイド `docs/user-guide.md`、ESP32 CSIノード資料 `firmware/esp32-csi-node/README.md`、Home Assistant連携資料 `docs/integrations/home-assistant.md` に進み、用途に合う構成を確認してください。Home Assistant連携の例として `--mqtt` フラグが記載されています。

## 変更履歴

- 2026-12-05: 初回登録

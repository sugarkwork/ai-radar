---
name: "Dune Weaver"
genre: "3d-motion"
url: "https://github.com/tuanchris/dune-weaver"
flags: ["unverified"]
risk_notes: "READMEはGPL-3.0と商用ライセンスのデュアルライセンスを説明している。GitHub APIのライセンス識別値は不明。商用利用条件の詳細はLICENSEまたは作者への確認が必要。 GitHub APIでライセンスを確認できていません。"
repo: "tuanchris/dune-weaver"
stars: 409
forks: 106
open_issues: 12
size_kb: 132165
language: "Python"
created: "2024-11-28"
updated: "2026-11-29"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/hsianghui/status/2134650154901000610"]
fetched_at: "2026-12-20T21:25:04.298099+00:00"
---

# Dune Weaver

## 出来ること

- パターンの閲覧・アップロード、描画進捗の表示、プレイリスト、LED同期、静音時間の設定、複数テーブル制御、MQTT経由のHome Assistant連携をREADMEが説明している。

## 目的・背景

- Raspberry PiがパターンをG-codeへ変換し、USB接続されたFluidNC搭載DLC32/ESP32が2基のステッパーモーターを制御する砂絵テーブル。パターンは角度と正規化距離の極座標で表す。

## 依存関係

- README記載の構成はRaspberry Pi、FluidNC搭載DLC32/ESP32、NEMA 17モーター2基。Web UIはReact。LEDにはネイティブDW LEDまたはWLEDを使用できる。

## 実行条件

- Raspberry Pi向けのセットアップスクリプトがDocker導入、リポジトリの取得、アプリ起動を行うと記載。機械部品と配線の詳細は公式ドキュメントを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、`curl -fsSL https://raw.githubusercontent.com/tuanchris/dune-weaver/main/setup-pi.sh -o setup-pi.sh` で取得し、`bash setup-pi.sh` で実行する。完了後にブラウザーからUIを開く。自作パターンは`.thr`テキストに1行ずつ角度（ラジアン）と中心からの距離（0〜1）を記述する。

## 変更履歴

- 2026-12-20: 初回登録

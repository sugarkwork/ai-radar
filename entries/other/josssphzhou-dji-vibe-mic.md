---
name: "Vibe Mic 3"
genre: "other"
url: "https://github.com/JosssphZhou/dji-vibe-mic"
repo: "JosssphZhou/dji-vibe-mic"
license: "MIT"
stars: 74
language: "Swift"
created: "2026-12-29"
updated: "2026-12-30"
forks: 5
open_issues: 2
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 13662
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、統合版の実機Mic 3テストは未完了。Power操作は録音・ノイズキャンセリング状態の変化から判定され、短い録音ファイルが残る場合がある。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/masahirochaen/status/2138031343221239876"]
fetched_at: "2026-12-31T10:12:30.840828+00:00"
---

# Vibe Mic 3

## 出来ること

- DJI Mic 3送信機のリンクボタンと電源ボタンを、Fn、Return、⌘ZなどのMacショートカットに割り当てる。ショートカットは変更でき、設定はローカルに保存される。READMEでは、Fn単押しで音声入力を開始できるアプリを例としている。

## 目的・背景

- DJI Mic 3のUSB接続受信機を使い、送信機のボタン操作からMacのショートカットを送る独立コミュニティ製アプリ。READMEによると、Misakago/dji-vibe-micをforkし、Mic 3向けのUSB制御と電源ボタン操作を追加している。DJI公式製品ではない。

## 依存関係

- README記載のビルド要件はXcode command line tools、Swift 6.2以降、C++17。libusbソースをバンドルし、ビルドスクリプトがオフラインで検証・ビルドする。通常利用時の追加依存関係はREADMEに明記されていない。

## 実行条件

- 配布版はApple silicon搭載Mac、macOS 26以降。DJI Mic 3受信機をUSB接続し、送信機をペアリングして使う。ショートカットの送信にはアクセシビリティ、リンクボタンの読み取りには入力監視の許可が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のv0.2.1配布ZIPを展開し、Vibe Mic 3.appをApplicationsへ移動。受信機をUSB接続して送信機をペアリングし、必要な権限を許可して「Start listening」を選ぶ。空の文書で操作を試す。録音を残したくない場合は、Power操作を使う前にListeningを一時停止する。

## 変更履歴

- 2026-12-31: 初回登録

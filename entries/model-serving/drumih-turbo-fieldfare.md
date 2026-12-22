---
name: "TurboFieldfare"
genre: "model-serving"
url: "https://github.com/drumih/turbo-fieldfare"
repo: "drumih/turbo-fieldfare"
license: "Apache-2.0"
stars: 7511
language: "Swift"
created: "2026-07-17"
updated: "2026-11-24"
forks: 491
open_issues: 59
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 7
size_kb: 6254
archived: false
flags: ["unverified"]
risk_notes: "初回のモデル導入にはインターネット接続が必要。READMEが説明するオフライン利用はモデル導入後の実行を指す。投稿の「Fully offline」は初回導入も含むように読めるため、その点は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2122309962957484513"]
fetched_at: "2026-12-21T23:00:38.979724+00:00"
---

# TurboFieldfare

## 出来ること

- 公式READMEによると、Apple Silicon Mac上でGemma 4 26B-A4Bをローカル実行するSwift・Metal製ランタイム。共有部分とKVキャッシュをメモリに保持し、必要な専門家層をSSDから読み込む方式で、モデル全体をメモリに読み込まずに推論する。ネイティブMacアプリ、CLI、実験的なloopback OpenAI互換サーバーを提供。READMEは重みと4K KV cacheで約2 GBと記載している。

## 目的・背景

- READMEは、14.3 GBのモデル全体をメモリに載せず、8 GB RAMのMacでも実行できるようにすることを説明している。

## 依存関係

- Swift Package Managerが初回ビルド時にトークナイザー用のSwiftパッケージを取得・ビルドする。

## 実行条件

- Apple Silicon Mac、macOS 26、Metal 4、Swift 6.2以降とmacOS 26 SDK以降（Apple Command Line ToolsまたはXcode）、モデル導入用に約15 GBの転送と約14.3 GBの保存領域が必要。パッケージはarm64専用。初回モデル導入にはインターネット接続が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、ルートで `swift build -c release` を実行後、`.build/release/TurboFieldareMac` を起動する。アプリで「Download Model」を選びモデルを取得・導入し、完了後「Load Model」を選んでプロンプトを入力し「Generate」を実行する。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "AnyDecisionModel"
genre: "eval"
url: "https://github.com/mattt/AnyDecisionModel"
repo: "mattt/AnyDecisionModel"
license: "Apache-2.0"
stars: 68
language: "Swift"
created: "2026-09-21"
updated: "2026-12-27"
forks: 4
open_issues: 0
commits_30d: 27
commit_cadence: "daily"
commits_90d: 64
size_kb: 1741
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131381185901203889"]
fetched_at: "2026-12-27T18:04:31.516757+00:00"
---

# AnyDecisionModel

## 出来ること

- テキスト、JSON、添付ファイルを含む状態について、二択の確率、選択肢、順序尺度のスコアを問い合わせるSwift APIを提供する。System One、Gemini Decisions、OpenAI Decisionsの各形式と、MLX、Core AI、llama.cpp等のローカル方式に対応。添付の対応範囲はバックエンドごとに異なる。README記載の機能説明であり、個々のモデルの判定精度を独立に確認したものではない。

## 目的・背景

- READMEでは意思決定モデルに単一のAPIがないことを背景に、複数のAPI形式とローカル推論方式を共通のモデル・セッション形式で扱うパッケージとして説明している。

## 依存関係

- 基本構成はAppleのswift-http-typesに依存する。MLX、CoreAI、Llamaのtraitを有効にすると各ローカルバックエンドの依存関係が加わる。READMEはswift-huggingface 1.xを要求し、CoreAI traitはcoreai-kit 0.8.1以降の0.8系のみ受け付けるとしている。

## 実行条件

- Swift 6.2以降。macOS 26以降、iOS 26以降、またはLinux（コアライブラリおよびJev、Ollama、System One、Gemini、OpenAIバックエンド）。MLXはSwift 6.4以降、Apple silicon、Metal toolchainが必要。Core AIはビルドにXcode 27、実行にmacOS 27またはiOS 27が必要。llama.cppは対応するチャットテンプレートを持つGGUFモデルファイルが必要。Ollamaはv0.35.0以降、クラウドモデルはv0.40.5以降。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Package.swiftのdependenciesに `.package(url: "https://github.com/mattt/AnyDecisionModel", from: "0.11.0")` を追加し、コードで `import AnyDecisionModel`。`MLXDecisionModel`等からモデルを作り、`DecisionSession(model:state:)`を生成して、`probability(of:)`、`choice(_:from:)`、`score(_:levels:)`を呼び出す。ローカルバックエンドは必要なtraitをPackage.swiftで有効にする。

## 変更履歴

- 2026-12-27: 初回登録

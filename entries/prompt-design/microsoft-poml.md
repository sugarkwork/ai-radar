---
name: "POML (Prompt Orchestration Markup Language)"
genre: "prompt-design"
url: "https://github.com/microsoft/poml"
repo: "microsoft/poml"
license: "MIT"
stars: 4963
language: "TypeScript"
created: "2024-11-29"
updated: "2026-12-21"
forks: 256
open_issues: 73
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 28111
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2124167955210698983"]
fetched_at: "2026-12-26T14:35:13.582580+00:00"
---

# POML (Prompt Orchestration Markup Language)

## 出来ること

- HTML風のタグ（`<role>`、`<task>`、`<example>`など）でプロンプトの要素を整理し、`<document>`、`<table>`、`<img>`で外部データを埋め込むか参照できる。`<stylesheet>`またはインライン属性で表示形式を設定し、変数、ループ、条件分岐、`<let>`による変数定義を使ったテンプレートを記述できる。READMEはVS Code拡張の構文ハイライト、補完、プレビュー、診断、対話的テストと、Node.js（JavaScript/TypeScript）・Python SDKを案内している。

## 目的・背景

- READMEによると、プロンプト開発での構造の不足、多様なデータの統合、形式への敏感さ、ツール不足に対応するため、プロンプトの構成やデータ参照、表示形式を整理・管理するマークアップ言語として設計されている。信頼性向上などの効果はREADMEの説明であり、独立した実測結果は確認していない。

## 依存関係

- Node.jsでは`npm install pomljs`、Pythonでは`pip install poml`とREADMEに記載。VS Code拡張でプロンプトをテストする場合は、利用するLLMモデル、APIキー、エンドポイントの設定が必要。

## 実行条件

- READMEはNode.js SDK、Python SDK、VS Code拡張を案内している。プロンプトのテストには利用するLLMモデル、APIキー、エンドポイントが必要とされる。対応OSや各ランタイムの最小バージョンはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、`example.poml`を作成して`<poml>`内に`<role>`、`<task>`、`<img>`、`<output-format>`を記述し、参照画像を同じディレクトリに置く。Pythonでは`pip install poml`、Node.jsでは`npm install pomljs`でSDKを導入できる。VS Code拡張でプロンプトをテストする場合は、拡張設定にモデルプロバイダー、APIキー、エンドポイントを設定する。

## 変更履歴

- 2026-12-26: 初回登録

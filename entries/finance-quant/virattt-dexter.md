---
name: "Dexter"
genre: "finance-quant"
url: "https://github.com/virattt/dexter"
repo: "virattt/dexter"
license: "unknown"
stars: 28046
language: "TypeScript"
created: "2025-10-14"
updated: "2026-09-23"
forks: 3465
open_issues: 107
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 1759
archived: false
flags: ["unverified"]
risk_notes: "READMEの免責事項では、出力の正確性・完全性・適合性は保証されず、投資や実取引への利用を意図しないとしている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Bober_smart/status/2120244596152111206"]
fetched_at: "2026-11-30T08:51:43.038315+00:00"
---

# Dexter

## 出来ること

- 複雑な金融関連の質問を調査手順に分解し、金融データ取得ツールを選んで実行するエージェント。自己検証と反復、ループ検出およびステップ数制限を備えるとREADMEに記載。財務諸表データへのアクセスを説明している。

## 目的・背景

- 金融リサーチを段階的に進め、データに基づく回答を作成するためのプロジェクト。READMEでは教育・娯楽・情報提供目的とし、実取引や投資判断への利用を意図しないと明記している。

## 依存関係

- Bun v1.0以上、OpenAI APIキー、Financial Datasets APIキーが前提。ウェブ検索用のExa APIキーは任意（Tavilyもフォールバックとして記載）。Anthropic、Google、xAI、OpenRouterのAPIキーは任意で、Ollamaをローカル利用する場合の設定例もある。

## 実行条件

- README記載の手順では、環境変数にAPIキーを設定し、Bunで依存関係を導入して起動する。評価にはLangSmithを使うと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリをcloneしてディレクトリへ移動し、`bun install`を実行。必要なAPIキーを`.env`に設定して`bun start`で対話モードを起動する。

## 変更履歴

- 2026-12-04: 初回登録

---
name: "jev-harness"
genre: "agent-framework"
url: "https://github.com/TypeSafeAI/jev-harness"
repo: "TypeSafeAI/jev-harness"
license: "MIT"
stars: 47
language: "TypeScript"
created: "2026-09-22"
updated: "2026-12-22"
forks: 14
open_issues: 5
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 17
size_kb: 2061
archived: false
flags: ["unverified"]
risk_notes: "READMEはresearch-stageと明記。パッケージ内にJevへのライブ接続、ホストの認可、提案の実行は実装されていない。ベンチマークの数値はスクリプト化されたモック値で、Jevの測定結果ではない。公式製品とは独立したコミュニティリポジトリ。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132468391872958507"]
fetched_at: "2026-12-26T17:09:47.965106+00:00"
---

# jev-harness

## 出来ること

- 提案のスキーマ、対象範囲、ファイルパス、差分を検証し、検証結果とJevレビュー結果から決定表で判定するための契約・型・補助コードを提供する。ホスト側がスナップショット取得、Jev接続、認可、実行を担う。

## 目的・背景

- LLMが提案したアクションについて、Jevが答える4つの質問とコードによる検証を組み合わせ、ホストが判断に使える証拠を作る研究段階の提案レビュー契約。

## 依存関係

- READMEのQuick startではNode 22以上とpnpmを指定。

## 実行条件

- README記載の手順はリポジトリをcloneし、pnpm install --frozen-lockfile、pnpm verify、pnpm bench:reviewを実行する。これらのオフラインチェックにAPIキーは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、git clone https://github.com/TypeSafeAI/jev-harness.git、cd jev-harness、pnpm install --frozen-lockfile、pnpm verify、pnpm bench:reviewを実行する。bench:reviewは25件の合成提案レビュー用フィクスチャを検証のみの経路と、検証＋ラベル付きモック通信の経路で実行する。

## 変更履歴

- 2026-12-26: 初回登録

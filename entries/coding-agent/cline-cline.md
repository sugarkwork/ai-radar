---
name: "Cline"
genre: "coding-agent"
url: "https://github.com/cline/cline"
flags: ["unverified"]
risk_notes: "投稿にある v4.1.29／v4.1.30 の個別変更内容は添付READMEでは確認できない。JetBrainsプラグインのソースは非公開と記載。"
repo: "cline/cline"
stars: 72271
forks: 8207
open_issues: 1931
size_kb: 640006
language: "TypeScript"
created: "2024-07-06"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 33
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OLDPANN/status/2135001123115184516"]
fetched_at: "2026-12-21T13:59:24.181266+00:00"
---

# Cline

## 出来ること

- READMEによると、複数ファイルの編集、差分レビュー、チェックポイントによる取り消し、端末コマンドの実行が可能。Planで調査・計画し、Actで実行する。Ollama、LM Studio、各種クラウドAPIに対応すると記載。

## 目的・背景

- IDE、端末、デスクトップで利用するコーディングエージェント。プロジェクト固有の指示を .clinerules に定義できる。

## 依存関係

- CLIの導入例は npm。SDKはNode.js向け。デスクトップ版はTauri、Bun、Next.jsを使用すると記載。

## 実行条件

- デスクトップ版はmacOS・Windows。VS Code拡張とJetBrainsプラグインの配布先も案内されている。モデルは利用するプロバイダーやローカル環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- VS Code MarketplaceでClineをインストールする。CLIを使う場合は npm i -g cline を実行。READMEのCLI例では cline "Run tests and fix any failures" で依頼を開始する。

## 変更履歴

- 2026-12-22: 初回登録

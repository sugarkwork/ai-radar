---
name: "Sculptor"
genre: "coding-agent"
url: "https://github.com/imbue-ai/sculptor"
repo: "imbue-ai/sculptor"
license: "MIT"
stars: 291
language: "Python"
created: "2025-08-07"
updated: "2026-12-25"
forks: 26
open_issues: 31
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22609
archived: false
flags: ["unverified"]
risk_notes: "READMEはexperimental research previewとしており、バグや大きな仕様変更の可能性を明記。外部コントリビューションは現時点で大量には受け入れられない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136423711637160032"]
fetched_at: "2026-12-25T23:35:28.676997+00:00"
---

# Sculptor

## 出来ること

- コーディングエージェントを並列実行するデスクトップアプリ。リポジトリを接続してコードの隔離されたworkspaceを作成し、エージェントに作業を依頼して、完了後に変更をレビューしmainへ取り込む流れをREADMEが案内している。既存workspaceにエージェントを追加して同じプロジェクトで協業させることもできる。Claude CodeとPiの統合に対応し、ターミナルベースのエージェントも実行・管理可能。

## 目的・背景

- Imbueが、複数エージェントを使うソフトウェア開発の進め方を探り、開発者がエージェントの変更を確認・管理できるようにする目的で開発。READMEでは実験的なresearch previewと位置づけ、エージェントを用いた厳密なエンジニアリングのあり方を学んでいる段階と説明している。

## 依存関係

- READMEには利用者側の依存関係の一覧なし。統合済みハーネスとしてClaude CodeとPiが案内されている。

## 実行条件

- READMEが配布先として案内するのはApple Silicon搭載Mac、Linux、Linux ARM64。Windowsの配布はREADMEに記載なし。ローカル開発の詳細はGetting Started文書を参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応OS向けの配布物を取得して起動し、リポジトリを接続する。workspaceを作成してエージェントに依頼し、完了した変更をレビューしてmainへ取り込む。別のエージェントを同じworkspaceに追加することもできる。

## 変更履歴

- 2026-12-25: 初回登録

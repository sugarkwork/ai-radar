---
name: "Osaurus"
genre: "agent-framework"
url: "https://github.com/osaurus-ai/osaurus"
repo: "osaurus-ai/osaurus"
license: "MIT"
language: "Swift"
created: "2025-08-17"
updated: "2026-12-23"
open_issues: 264
size_kb: 293970
archived: false
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "サンドボックスはmacOS 26以降。完全オフライン動作はローカルモデル利用時に限られ、クラウドモデルや外部接続機能では通信が発生する。"
stars: 8332
forks: 510
commits_30d: 100
commits_90d: 100
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2122886764696080420"]
fetched_at: "2026-12-23T10:47:37.097630+00:00"
---

# Osaurus

## 出来ること

- READMEによると、独自のプロンプト・モデル・ツール・メモリ・作業フォルダーを持つエージェントを作成できる。OpenAI・Anthropic互換APIとMCPのサーバー／クライアントを提供し、ワークフローや自動化にも対応する。

## 目的・背景

- モデルを切り替えてもエージェント、メモリ、ツールをMac上に保持するためのネイティブAI実行環境。

## 依存関係

- ローカルモデルはApple Silicon上でMLXを使用する。Apple Foundation ModelsにはmacOS 26以降とApple Intelligenceが必要。クラウド利用時は対応プロバイダーを選択する。

## 実行条件

- Apple Silicon搭載Mac向けのSwift製アプリ。Linux VMによるコード実行はmacOS 26以降。ブラウザー操作とコンピューター操作は初期状態で無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Download for Mac」からOsaurus.dmgを取得してアプリを起動する。初回起動時にローカルモデル、Osaurus Cloud、既存AIアカウントのいずれかを選択する。Orchestratorに依頼し、設定変更の承認カードを確認する。

## 変更履歴

- 2026-12-23: 初回登録

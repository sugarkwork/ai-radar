---
name: "Memory OS"
genre: "agent-framework"
url: "https://github.com/ClaudioDrews/memory-os"
repo: "ClaudioDrews/memory-os"
license: "MIT"
stars: 1457
language: "Python"
created: "2026-05-31"
updated: "2026-12-23"
forks: 136
open_issues: 12
commits_30d: 57
commit_cadence: "daily"
commits_90d: 57
size_kb: 844
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された実行検証はUbuntu 24.04、Hermes v1.0.0と特定のモデル・設定に限られます。他のLLMプロバイダー、モデル、メッセージングプラットフォームでの動作は未確認とREADMEに記載されています。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138122932907843841"]
fetched_at: "2026-12-31T12:32:46.520966+00:00"
---

# Memory OS

## 出来ること

- Hermes Agentに、会話履歴の検索、構造化された事実の保存・検索、WikiやFabricの記憶、セッションへの関連コンテキスト注入を追加する。READMEでは、会話履歴をQdrantに10分ごとに索引化し、意味検索とキーワード検索を行うと説明しています。

## 目的・背景

- READMEによると、Hermes Agentでプロジェクト、決定、推論などの記憶をセッションをまたいで再利用するための仕組みです。v0.4.0ではREADMEの約束とコードを照合し、ライブセッションで見つかった不具合や制約を記録したと作者が説明しています。

## 依存関係

- READMEに記載された構成要素はHermes CLI、Qdrant、埋め込みモデルまたは埋め込みエンドポイントです。ローカル埋め込みの例として`qwen3-embedding:0.6b`が挙げられています。完全な依存一覧はこの入力のREADME抜粋では確認できません。

## 実行条件

- README記載のライブ検証環境は使い捨てのUbuntu 24.04 VM、Hermes v1.0.0、ローカル埋め込みです。ライブセッションは`deepseek/deepseek-v4.1-flash`で実行したと作者が報告しています。他のプロバイダー、モデル、メッセージングプラットフォームは未検証とREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは`setup.sh`がHermesのfact providerを導入・選択し、自動抽出を有効にすると説明しています。Hermes CLIがPATH、`~/.local/bin`またはHermesホームに見つからない場合、インストーラーは失敗として終了します。README抜粋に含まれない完全なコマンドや設定値はここでは補っていません。

## 変更履歴

- 2026-12-31: 初回登録

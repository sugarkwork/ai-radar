---
name: "Hermes Paperclip Adapter"
genre: "agent-framework"
url: "https://github.com/NousResearch/hermes-paperclip-adapter"
repo: "NousResearch/hermes-paperclip-adapter"
stars: 2131
forks: 413
open_issues: 143
size_kb: 50
language: "TypeScript"
created: "2026-03-11"
updated: "2026-04-04"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134499119955648857"]
fetched_at: "2026-12-21T10:21:29.445053+00:00"
---

# Hermes Paperclip Adapter

## 出来ること

- Paperclip のハートビートから Hermes CLI を起動し、結果・費用・使用量・セッション状態を返す。README によると、コメントによる起動、スキルの一覧・同期、モデル設定の検出、出力の構造化、任意のファイルシステムチェックポイントに対応する。実機での動作は未検証。

## 目的・背景

- Paperclip のタスク管理と Hermes のツール実行を接続する。アダプターは Hermes を単一クエリモードで起動し、設定に応じてセッションを再開する。

## 依存関係

- README の前提条件は Hermes Agent、Python 3.10 以上、LLM API キー。導入には npm を使用する。README は Anthropic、OpenRouter、OpenAI のいずれかのキーを前提条件に挙げる。

## 実行条件

- Paperclip サーバーのアダプターレジストリに登録して利用する。設定例ではタイムアウト300秒、セッション永続化有効。ワークツリー分離とチェックポイントは既定で無効。OS の対応範囲は README に明記されていない。ライセンスは README 上 MIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hermes Agent と Python 3.10 以上を用意し、LLM API キーを設定する。
2. `npm install hermes-paperclip-adapter` を実行する。
3. README の Quick Start に従い `server/src/adapters/registry.ts` に `hermes_local` を登録する。
4. Paperclip で `adapterType` を `hermes_local` にしてエージェントを作成する。
5. Issue を作成して割り当てる。

## 変更履歴

- 2026-12-22: 初回登録

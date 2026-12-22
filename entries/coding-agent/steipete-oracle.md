---
name: "Oracle"
genre: "coding-agent"
url: "https://github.com/steipete/oracle"
repo: "steipete/oracle"
stars: 4082
forks: 434
open_issues: 6
size_kb: 92278
language: "TypeScript"
created: "2025-11-14"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 35
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134178100535566490"]
fetched_at: "2026-12-22T12:51:20.868367+00:00"
---

# Oracle

## 出来ること

- プロンプトと指定ファイルをまとめ、APIまたはログイン済みブラウザー経由でモデルに送信し、回答をセッションに保存する。ファイルの選択・除外、送信前の内容確認、複数モデルの実行、セッション再開、MCP連携を提供する。

## 目的・背景

- コードレビューなどで、関連ファイルを行番号付きの文脈としてモデルに渡すためのツール。長時間の応答を保存し、後から確認できるとREADMEは説明している。

## 依存関係

- Node.js 24以上。API利用時は選択したプロバイダーのキーが必要。ブラウザーモードではChromeと初回ログインが必要。ローカルのrenderモードはアカウントやキー不要。

## 実行条件

- Homebrewによる導入はmacOS・Linux向け。npmでのグローバル導入も案内されている。APIとブラウザーは --engine で明示選択できる。実行履歴の保存先は ~/.oracle/sessions。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install -g @steipete/oracle で導入する。oracle --render -p "Review the package metadata for release risks" --file package.json で送信内容を確認する。モデルの回答が必要ならエンジンを設定して --render を外す。履歴は oracle status --hours 72 で確認できる。

## 変更履歴

- 2026-12-22: 初回登録

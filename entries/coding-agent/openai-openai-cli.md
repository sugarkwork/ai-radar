---
name: "OpenAI CLI"
genre: "coding-agent"
url: "https://github.com/openai/openai-cli"
repo: "openai/openai-cli"
license: "Apache-2.0"
stars: 1190
language: "Go"
created: "2026-05-01"
updated: "2026-12-02"
forks: 97
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17469
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2120439968631820683"]
fetched_at: "2026-12-02T05:57:01.849775+00:00"
---

# OpenAI CLI

## 出来ること

- OpenAI REST APIへのリクエスト、画像生成、ファイルのアップロードと情報取得、バッチリクエストの実行、モデルやファイル情報のJSON/JSONL出力などに使える。コマンドとオプションのヘルプはAPIキーやネットワーク接続なしで表示できる。

## 目的・背景

- OpenAI REST APIをコマンドラインから操作する公式ツール。コマンド体系はAPIのリソースに沿っている。コーディングエージェントを探している場合はCodex CLIを使うようREADMEに案内がある。

## 依存関係

- READMEで明示された手順では、Goからインストールする場合にGo 1.26以降が必要。JSON出力例ではjqを使用している。

## 実行条件

- APIリクエストにはOPENAI_API_KEYを環境変数またはシークレットマネージャーから設定する。管理APIには別途OPENAI_ADMIN_KEYが必要。コマンドヘルプとopenai exploreはAPIキー不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のHomebrew手順は `brew install openai/tools/openai`。Goを使う場合はGo 1.26以降で `go install github.com/openai/openai-cli/cmd/openai@latest` を実行する。インストール確認は `openai --version`。APIリクエスト例は `openai responses create --input "Say this is a test"`。

## 変更履歴

- 2026-12-04: 初回登録

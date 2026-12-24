---
name: "LLM"
genre: "other"
url: "https://github.com/simonw/llm"
repo: "simonw/llm"
license: "Apache-2.0"
stars: 12988
language: "Python"
created: "2023-04-01"
updated: "2026-12-14"
forks: 1216
open_issues: 968
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 82
size_kb: 3031
archived: false
flags: ["unverified"]
risk_notes: "元投稿の抜粋は複数の「second brain」リポジトリを紹介していますが、対象として指定されたsimonw/llmとの関係は抜粋から確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2133838427204514025"]
fetched_at: "2026-12-24T18:32:13.461242+00:00"
---

# LLM

## 出来ること

- CLIツールおよびPythonライブラリとして、リモートAPI経由またはローカルで実行する多数の大規模言語モデルを利用できます。プロンプト実行、プロンプトと応答のSQLite保存、埋め込み生成、テキストや画像からの構造化データ抽出、モデルへのツール実行権限付与がREADMEに記載されています。

## 目的・背景

- READMEでは、コマンドラインから言語モデルを利用するツールとして紹介されています。

## 依存関係

- READMEにはPythonライブラリとしての利用と、pip、Homebrew、pipx、uvによる導入方法があります。個別の依存パッケージ一覧はこのREADME抜粋では確認できません。

## 実行条件

- README記載の導入方法は `pip install llm`、`brew install llm`、`pipx install llm`、`uv tool install llm` です。API経由のモデルではAPIキーが必要な例が示され、OpenAI互換エンドポイントは認証が必要な場合に `--key` を指定できます。ローカルモデル利用ではプラグインとモデル実行環境の導入例としてOllamaが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install llm` で導入し、OpenAI APIを使う場合は `llm keys set openai` でキーを設定してから `llm "Ten fun names for a pet pelican"` を実行します。Ollamaの例では `llm install llm-ollama` とモデル取得後、`llm -m llama3.2:latest 'What is the capital of France?'` を実行します。

## 変更履歴

- 2026-12-24: 初回登録

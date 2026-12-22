---
name: "Cognee"
genre: "rag"
url: "https://github.com/topoteretes/cognee"
repo: "topoteretes/cognee"
stars: 34108
forks: 3630
open_issues: 586
size_kb: 320331
language: "Python"
created: "2023-08-16"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2134880497083822092"]
fetched_at: "2026-12-21T07:26:29.961550+00:00"
---

# Cognee

## 出来ること

- 文書、コード、会話を自己ホスト型の知識グラフに取り込み、エージェントから検索・再利用できる。remember、recall、forget、improve を提供する。セッション単位の保存と検索にも対応する。

## 目的・背景

- 作者は、エージェントがセッションをまたいでプロジェクトの判断や学習内容を再利用できるようにする基盤として説明している。

## 依存関係

- Python パッケージ cognee。標準の生成回答には LLM API キーを設定する。キーなしのローカル処理には gliner extra を使用する。ローカル UI の起動には Node.js/npm、UI の MCP サービスには Docker が必要。

## 実行条件

- README は Python 3.10–3.14 を指定。既定の LLM は OpenAI。キーなしでは GLiNER とローカル埋め込みモデルを初回使用時に取得する。生成回答と一部のメディア処理にはキーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `uv pip install cognee` を実行する。
2. 実行ディレクトリの `.env` に `LLM_API_KEY="your_openai_api_key"` を設定する。
3. `cognee-cli remember "Cognee turns documents into AI memory."` で保存し、`cognee-cli recall "What does Cognee do?"` で検索する。
キーなしの場合は `uv pip install "cognee[gliner]"` を使用し、キー設定を省略する。キーなしの recall は一致する文章を返すと README は説明している。

## 変更履歴

- 2026-12-22: 初回登録

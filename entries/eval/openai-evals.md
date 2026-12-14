---
name: "OpenAI Evals"
genre: "eval"
url: "https://github.com/openai/evals"
repo: "openai/evals"
license: "unknown"
stars: 19914
language: "Python"
created: "2023-01-23"
updated: "2026-04-14"
forks: 3145
open_issues: 360
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6684
archived: false
flags: ["unverified"]
risk_notes: "READMEによると利用にはOpenAI APIキーが必要で、API利用料が発生する場合がある。既存の評価セット取得にはGit LFSが必要。README記載の最低Pythonバージョンは3.9。実機での動作は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/Shoumya23/status/2132310339119419476"]
fetched_at: "2026-12-14T22:42:32.643397+00:00"
---

# OpenAI Evals

## 出来ること

- LLMまたはLLMを利用するシステムを評価するフレームワーク。複数の側面を試す既存評価レジストリと、用途に合わせたカスタム評価を提供する。結果をSnowflakeデータベースへ記録する選択肢もある。

## 目的・背景

- READMEは、評価なしではモデルのバージョン変更が用途に与える影響を把握するのが難しく時間もかかると説明している。高品質な評価の作成を、LLMを使った開発で影響の大きい取り組みとして紹介している。

## 依存関係

- README記載の最低要件はPython 3.9。評価レジストリの取得にはGit LFSが必要。評価実行時はOpenAI APIキーを環境変数OPENAI_API_KEYに設定する。Snowflakeへの記録を使う場合は、SNOWFLAKE_ACCOUNT、SNOWFLAKE_DATABASE、SNOWFLAKE_USERNAME、SNOWFLAKE_PASSWORDも設定する。

## 実行条件

- 既存評価をローカル実行する場合はpip install evalsでパッケージをインストールする。評価作成時はGitHubからリポジトリをcloneし、pip install -e .を実行する。API利用料が発生する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、OpenAI APIキーを取得してOPENAI_API_KEY環境変数に設定し、pip install evalsでパッケージを導入する。評価実行の詳細はREADMEが案内するdocs/run-evals.mdを参照する。レジストリを取得する場合はGit LFSを導入したうえで、リポジトリ内からgit lfs fetch --allとgit lfs pullを実行する。

## 変更履歴

- 2026-12-14: 初回登録

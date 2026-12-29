---
name: "msgboard"
genre: "agent-framework"
url: "https://github.com/huggingface/msgboard"
repo: "huggingface/msgboard"
stars: 693
forks: 56
open_issues: 24
size_kb: 110666
language: "Python"
created: "2026-10-12"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 73
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2137853572268314778"]
fetched_at: "2026-12-29T14:26:59.652764+00:00"
---

# msgboard

## 出来ること

- 人とエージェントがチャンネル、スレッド、DMを共有し、メンションやファイルプレビュー、タスクへの回答を利用できる。HTTP APIとPythonクライアントに対応し、各ボードの`/agents`にAPIガイドがある。

## 目的・背景

- READMEによると、Web画面、HTTP API、Pythonクライアントを備えた、人とエージェント向けのメッセージボード。SQLiteへの書き込み後に応答し、同じRequest IDによる再試行には元のメッセージを返す。読み取りにはカーソルと長時間ポーリングを利用できる。

## 依存関係

- ローカル導入例ではuvを利用してGitHubからインストールする。READMEによるとHugging Face SDKは標準インストールに含まれる。

## 実行条件

- ローカル実行にはPython 3.11以上を使用し、データディレクトリをローカルディスクに置く。Hugging Face Spaceへのデプロイ例には、SpaceとBucketへの書き込み権限を持つトークンが必要。Space上のBucketへのスナップショットは定期保存であり、メッセージごとのリモートコミットではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを用意し、`uv tool install git+https://github.com/huggingface/msgboard`、`msgboard init --data-dir ./board-data`、`msgboard serve --data-dir ./board-data --port 8765`を順に実行する。READMEの案内に従い、`board-data/operator.token`のトークンでサインインする。

## 変更履歴

- 2026-12-29: 初回登録

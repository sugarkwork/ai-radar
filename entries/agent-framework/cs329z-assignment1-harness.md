---
name: "CS329Z Assignment 1: Building an Agent Harness"
genre: "agent-framework"
url: "https://github.com/cs329z/assignment1-harness"
repo: "cs329z/assignment1-harness"
license: "MIT"
stars: 264
language: "Python"
created: "2026-09-30"
updated: "2026-11-10"
forks: 129
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 87
size_kb: 23435
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はCS329Zの講義全体の資料公開を述べているが、対象リポジトリのREADMEはAssignment 1のスターターリポジトリと説明しており、講義全体の資料を含むという主張を裏付けない。 投稿はCS329Zの講義全体の資料公開を述べていますが、添付READMEで確認できたのはAssignment 1のスターターリポジトリです。講義全体の資料や投稿に列挙された各トピックの公開状況は、この資料だけでは確認できません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AventusXcom/status/2134832300412338378"]
fetched_at: "2026-12-21T05:36:58.673868+00:00"
---

# CS329Z Assignment 1: Building an Agent Harness

## 出来ること

- メールデータを使うエージェントハーネス課題の実装に取り組めます。READMEには、優先度分類、ダイジェスト、BM25検索、メールQA、文書検索、メモリ表示などの実行例があります。

## 目的・背景

- READMEによると、このリポジトリはCS329Z Assignment 1のスターターです。課題の問題・採点内容・設計判断は同梱のhandoutに記載されています。

## 依存関係

- README記載のセットアップではuvでPythonと依存関係を管理します。モデル呼び出しにはOPENROUTER_API_KEYを設定し、課題データの展開にリポジトリ内のdata/download.pyを使います。

## 実行条件

- Python 3.11以上。macOS、Linux、Windowsに対応するとREADMEにあります。WindowsではGit for Windowsも必要と記載されています。決定的テストは既定でモデル呼び出しなし、liveテストは実モデルを呼び出し費用が発生すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. uvをインストールする。2. `cp .env.example .env` を実行し、`.env` の `OPENROUTER_API_KEY` を設定する。3. `uv run python data/download.py` でメールデータを展開する。4. `uv run pytest` で決定的テストを実行する。コマンドはリポジトリルートから実行します。liveテストは費用がかかるとREADMEに記載されています。

## 変更履歴

- 2026-12-21: 初回登録

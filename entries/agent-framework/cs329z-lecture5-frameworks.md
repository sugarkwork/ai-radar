---
name: "CS329Z Lecture 5: Frameworks"
genre: "agent-framework"
url: "https://github.com/cs329z/lecture5-frameworks"
repo: "cs329z/lecture5-frameworks"
license: "MIT"
language: "Jupyter Notebook"
flags: ["unverified"]
risk_notes: "ノートブック全体のOpenRouter利用額はREADME記載の概算（約1セント）で、独立確認していない。実行結果や実用性も独立検証していない。"
stars: 50
forks: 29
open_issues: 0
size_kb: 154
created: "2026-10-02"
updated: "2026-10-07"
archived: false
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AventusXcom/status/2134832300412338378"]
fetched_at: "2026-12-21T05:33:00.297581+00:00"
---

# CS329Z Lecture 5: Frameworks

## 出来ること

- READMEによると、Lecture 5に沿ってDSPy、LangGraph、Temporalを使うコードをノートブックで実行できる。tinycalはエージェントが操作するカレンダーアプリで、ブラウザーUIとPython SDKを備えると説明されている。

## 目的・背景

- READMEでは、このリポジトリをLecture 5のコードを追うためのものとして案内している。ノートブックのセルは上から順に実行し、Part 2と3はPart 1で作成したオブジェクトを再利用すると記載されている。

## 依存関係

- README記載では、uv経由でPython 3.12、DSPy、LangGraph、Temporal、Jupyterを導入する。LLM利用にはOpenRouter APIキーが必要。tinycal自体はPython標準ライブラリのみと説明されている。

## 実行条件

- README記載では、macOS、Linux、Windowsで実行できる。Windowsではsetup.shをGit Bashから実行する。ノートブックはTemporalのローカル開発サーバーを起動し、初回実行時にSDKがバイナリをダウンロードする。VS Codeで実行する場合はPython 3.12の.venvカーネルを選ぶ手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内: `git clone https://github.com/cs329z/lecture5-frameworks.git`、`cd lecture5-frameworks`、`./setup.sh`。WindowsではGit Bashから実行する。手動セットアップの場合はuvを用意して`uv sync`を実行し、`.env.example`を`.env`にコピーして`OPENROUTER_API_KEY`を設定する。ノートブックは`uv run jupyter lab`などで起動する。

## 変更履歴

- 2026-12-21: 初回登録

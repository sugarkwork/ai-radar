---
name: "Think Stats 第3版の教材・ノートブック"
genre: "other"
url: "https://github.com/AllenDowney/ThinkStats"
repo: "AllenDowney/ThinkStats"
license: "MIT"
stars: 1352
language: "Jupyter Notebook"
created: "2024-06-14"
updated: "2026-11-10"
forks: 213
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 27
size_kb: 414439
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119976083668033724"]
fetched_at: "2026-11-26T18:12:40.261461+00:00"
---

# Think Stats 第3版の教材・ノートブック

> 出典の確認日時: 2026-11-26 18:12 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Think Stats 第3版のノートブック、データ、補足資料を利用できます。書籍はオンラインで閲覧でき、ノートブックを実行できます。解答なし・解答付きのノートブックZIPも案内されています。

## 目的・背景

- READMEによると、このリポジトリはThink Stats第3版のノートブック、データ、補足資料を収録しています。

## 依存関係

- READMEにはノートブック実行に必要なパッケージを記載したrequirements.txtと、開発用パッケージを記載したrequirements-dev.txtがあります。uv向けにはpyproject.tomlがあり、開発用ツールを省く場合はuv sync --no-devを使うと案内されています。

## 実行条件

- README記載のuv手順は、uv syncの後にuv run jupyter labを実行します。Makefileには書籍用Conda環境の作成手順があると記載されています。個別の環境での実行確認は行っていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、uvを使う場合はリポジトリでuv syncを実行し、その後uv run jupyter labを実行します。複製せずにノートブックを使う場合は、解答なしのThinkStats.zipをダウンロードする方法も記載されています。

## 変更履歴

- 2026-12-05: 初回登録

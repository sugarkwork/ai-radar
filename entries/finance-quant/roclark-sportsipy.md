---
name: "Sportsipy"
genre: "finance-quant"
url: "https://github.com/roclark/sportsipy"
flags: ["unverified"]
risk_notes: "READMEによるとデータ取得元は sports-reference.com で、対象は北米の主要リーグや各国のサッカーリーグなどの統計です。投稿文にあるオッズ、負傷情報、ニュース、ライン変動の取得・比較はREADMEで確認できません。READMEは積極的な開発を終了したと記載しています。"
repo: "roclark/sportsipy"
stars: 578
forks: 196
open_issues: 130
size_kb: 5593
language: "Python"
created: "2018-05-08"
updated: "2025-01-31"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2124982573009195279"]
fetched_at: "2026-12-27T18:02:54.558328+00:00"
---

# Sportsipy

## 出来ること

- READMEによると、sports-reference.com のスポーツ統計をPythonから取得し、チーム、試合日程、試合結果や個別指標などを参照できます。MLB、NBA、NFL、NHL、大学スポーツ、サッカー等の利用例が掲載されています。オッズ、負傷情報、ニュースの集約や賭けの予測機能はREADMEから確認できません。

## 目的・背景

- READMEは、スポーツ統計をPythonベースのアプリケーション、特にデータ分析や機械学習用途で扱いやすくするAPIとして説明しています。

## 依存関係

- READMEには、PyPI版を `pip install sportsipy` で導入する手順があります。リポジトリから導入する場合は `requirements.txt` の依存関係をpipでインストールする手順が記載されています。

## 実行条件

- Python向けパッケージです。READMEには特定のPythonバージョンやOSの要件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は `pip install sportsipy` です。例として、`from sportsipy.nba.teams import Teams` と `Teams()` でNBAチームを取得し、各チームの名前や略称を表示しています。

## 変更履歴

- 2026-12-27: 初回登録

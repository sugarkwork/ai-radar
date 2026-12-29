---
name: "Garage"
genre: "other"
url: "https://github.com/iprotsiuk/garage"
flags: ["unverified"]
risk_notes: "整備手順やトルク値は車両の年式・仕様によって異なる。実作業前に対象車両のサービスマニュアルで確認する必要がある。READMEはAIエージェントによるモデル・手順の作成を説明しているが、その正確性は独立検証していない。"
repo: "iprotsiuk/garage"
stars: 181
forks: 28
open_issues: 6
size_kb: 54535
language: "Python"
created: "2026-12-27"
updated: "2026-12-29"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/RoundtableSpace/status/2137937940328362190"]
fetched_at: "2026-12-29T22:06:39.410024+00:00"
---

# Garage

## 出来ること

- READMEによると、車種と作業を選び、3Dモデル上で対象部品や工具、締め付けトルクを確認しながら整備手順を見られる。Miata向けには24作業、約1,200部品、29の配線回路があると説明している。車種ごとにモデルと作業の収録状況は異なる。

## 目的・背景

- 車の所有者が整備情報を得られる、コミュニティ構築の3Dライブラリを目指すプロジェクト。READMEは、AIエージェントがスキャンからモデルを作り、整備手順の作成や貢献のレビューなどを行うと説明している。

## 依存関係

- ローカル実行にはGitとGit LFS、Python 3.11以降、curl、ブラウザーが必要。

## 実行条件

- READMEは、公開アプリをパソコンまたはスマートフォンのブラウザーで利用できると説明している。ローカル実行では3Dファイルの取得が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開アプリはREADMEの「Open the app」から開ける。ローカルではリポジトリを取得し、`./update.py models`でモデルを取得した後、`python3 -m http.server 8000`でサーバーを起動する。

## 変更履歴

- 2026-12-29: 初回登録

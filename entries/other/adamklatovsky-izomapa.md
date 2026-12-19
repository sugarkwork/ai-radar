---
name: "izomapa"
genre: "other"
url: "https://github.com/adamklatovsky/izomapa"
repo: "adamklatovsky/izomapa"
license: "AGPL-3.0"
stars: 75
language: "JavaScript"
created: "2026-11-03"
updated: "2026-12-12"
forks: 44
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4082
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/dextune/status/2121951349227024425"]
fetched_at: "2026-12-19T04:18:23.128333+00:00"
---

# izomapa

## 出来ること

- READMEの説明では、OpenStreetMapやチェコのČÚZK等のオープンデータから、建物や地形、季節・天候などを含むアイソメトリックなピクセルアート地図を生成する。出力は事前レンダリングした画像タイルを表示する静的ウェブサイトで、ナビゲーションや正確な計測には向かないと明記されている。機能説明と性能値は作者の記載であり、独立検証ではない。

## 目的・背景

- 自治体、観光案内所、学校、地域団体などで使う地図や、地域の展示・学習用途を想定しているとREADMEに記載。チェコ国外ではČÚZK由来のレーザー計測高さ等が使えず、READMEはその場合OpenStreetMap由来の基本表示になると説明している。

## 依存関係

- README記載の初回セットアップは `./setup.sh`。説明ではPython環境、Node、Chromiumを用意する。

## 実行条件

- README記載のAIエージェント利用手順は、リポジトリを取得してエージェントで開き、「指定した都市のアイソメトリック地図を作る」と依頼する方法。Claude Codeで試したとあり、他のエージェントは未検証と記載されている。AIなしの場合は `./setup.sh`、`novy_mesto.py` で都市を設定し、`./postav.sh` でデータ取得と地図生成を行う。READMEは、地図を公開する前に現地に詳しい人が地区ごとに確認し、特に文章と事実を検証するよう注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のAIなしの例：`./setup.sh` を実行し、`.venv/bin/python novy_mesto.py "Chrastava"`（Windowsでは `.venv\\Scripts\\python`）で都市を設定、`./postav.sh` で地図を生成する。AIエージェントを使う場合は、リポジトリを取得してエージェントで開き、対象の都市名を指定して地図作成を依頼する。

## 変更履歴

- 2026-12-19: 初回登録

---
name: "LearnGraph"
genre: "other"
url: "https://github.com/SunnyBoy-y/LearnGraph"
repo: "SunnyBoy-y/LearnGraph"
license: "MIT"
stars: 614
language: "Python"
created: "2026-07-25"
updated: "2026-12-26"
forks: 50
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 130079
archived: false
flags: ["unverified"]
risk_notes: "READMEではearly developmentとされ、本番利用を避けるよう記載されています。投稿の「AIリアルタイム作図」「コードサンドボックス」などはREADMEに対応する記述がありますが、ここでは実機での動作を独立検証していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132454966740873413"]
fetched_at: "2026-12-26T16:40:40.565673+00:00"
---

# LearnGraph

## 出来ること

- 学習目標やPDF・論文をもとに知識グラフと学習経路を作成し、ノード単位の対話学習、マインドマップ・フローチャート表示、インタラクティブな演習やクイズ、Dockerサンドボックスでのコード実行、進捗・習熟度の記録を行うとREADMEに記載されています。Windows版、Dockerでのセルフホスト、既存サーバーに接続するAndroidクライアントが案内されています。

## 目的・背景

- READMEは、個別の質問への回答や散在する会話にとどまらず、学習目標から継続的に拡張できる知識グラフを作り、学習を案内することを目的として説明しています。プロジェクトはearly developmentで、評価・研究・共同作業向けとされています。

## 依存関係

- READMEのバッジにはPython 3.11+、FastAPI 0.115+、React 19とあります。macOSのソースビルドにはFlutter 3.50+、Node.js 20+、npm 10+、uvが必要と記載されています。Docker版の詳細な依存条件はこの抜粋では確認できません。

## 実行条件

- WindowsはEXEを実行する方法、macOSはソースからのビルド、複数ユーザー向けはDocker Compose、AndroidはDocker上の既存LearnGraphサーバーへの接続方法がREADMEに案内されています。Android APK単体では動作しないと明記されています。READMEは本番環境で使わないよう注意しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerでソースから起動する場合、Dockerを用意し、`git clone https://github.com/SunnyBoy-y/LearnGraph.git`、`cd LearnGraph`、`docker compose up -d --build`の順に実行します。その後、README記載のローカルURLを開いて登録します。初回アカウントがシステム管理者になるため、ネットワーク公開前にローカルで初期設定を完了するよう案内されています。

## 変更履歴

- 2026-12-26: 初回登録

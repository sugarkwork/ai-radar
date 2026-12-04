---
name: "ldraw-nova"
genre: "3d-motion"
url: "https://github.com/anteloc/ldraw-nova"
repo: "anteloc/ldraw-nova"
license: "AGPL-3.0"
stars: 574
language: "Python"
created: "2026-09-23"
updated: "2026-11-22"
forks: 56
open_issues: 1
commits_30d: 27
commit_cadence: "daily"
commits_90d: 77
size_kb: 352892
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、生成モデルは正しいとみなせる水準に達していない場合があったと作者が述べている。TypeSafe APIキーがない場合は再ランキング検索が使えず、全文検索に切り替わり、作者の見立てではモデル品質が下がる可能性がある。Webアプリにはログイン機能がないため、信頼できるネットワークでのみ実行するようREADMEが案内している。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120192260902101295"]
fetched_at: "2026-11-30T00:18:44.590421+00:00"
---

# ldraw-nova

## 出来ること

- 自然言語の指示を受けたエージェントが、構築ガイドや作例を参照し、JSONプランと既存のツールを使ってLDraw形式のLEGOモデルを作成する。レンダリング画像を確認して配置や見た目を反復調整し、LDrawのMPDモデル、各段階の時間情報、X線ボードや複数視点の画像を出力する。追加形式のエクスポートや動画は要求時のみ作成する。

## 目的・背景

- 作者は、エージェントに幾何計算を直接書かせるより、モデルを生成するPythonコードや構築例を使わせる方がうまくいくという実験上の見立てから、LDrawモデル作成用のツール群を開発した。READMEでは、過去の試作で生成モデルが正しいとみなせる水準に達しないことがあったと説明している。

## 依存関係

- ローカルCLI・エージェント利用では `./setup.sh` を実行する。Docker WebアプリではGit、Docker、および `ldraw-nova` と `ldraw-nova-docker` の同じタグのチェックアウトが必要。適切な部品や作例の検索で再ランキングを使うには `TYPESAFE_API_KEY` が必要で、未設定時は全文検索にフォールバックするとREADMEに記載されている。

## 実行条件

- Docker WebアプリはREADME記載の手順でイメージをビルドして起動する。初回ビルドには約5 GBのディスク容量が必要。アプリにログイン機能はないため、信頼できるネットワーク上でのみ実行するようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルCLI・エージェント利用は `./setup.sh` を実行する。Docker Webアプリは、`ldraw-nova` と `ldraw-nova-docker` を同じタグで並べて取得し、`ldraw-nova-docker` ディレクトリで `docker compose build`、続けて `docker compose up -d` を実行する。

## 変更履歴

- 2026-12-04: 初回登録

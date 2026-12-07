---
name: "OpenStitch"
genre: "coding-agent"
url: "https://github.com/heldernoid/openstitch"
repo: "heldernoid/openstitch"
license: "MIT"
stars: 7
language: "TypeScript"
created: "2026-04-04"
updated: "2026-11-06"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 13529
archived: false
flags: ["unverified"]
risk_notes: "READMEは、アプリに認証がなく、ローカルまたはプライベートネットワークでの利用を想定し、ポート3000・7001をインターネットに公開しないよう注意しています。モデルの「テスト済み」等は作者の記述であり、独立検証ではありません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/awe0_io/status/2120874630949081172"]
fetched_at: "2026-12-07T14:23:55.322989+00:00"
---

# OpenStitch

## 出来ること

- 公式READMEによると、自然言語の説明・スクリーンショット・スケッチからHTML画面コードを生成し、生成後に追加指示で調整できます。複数画面をキャンバス上に配置して遷移を設定し、Play Modeでクリック操作を試せます。エクスポートでは画面ごとのHTMLとDESIGN.mdをZIPでダウンロードできます。Play Modeの遷移はシミュレーションで、実際のルーターコードは生成されません。

## 目的・背景

- READMEは、画面の説明や画像・ラフスケッチから、操作可能なフロントエンドの試作を作るローカル実行可能なAI UI設計ツールと説明しています。

## 依存関係

- README記載の構成は、フロントエンドがReact 18、Vite、TypeScript、Tailwind、バックエンドがFastAPI（Python 3.11以上）、データベースがSQLite（aiosqlite）、AIがOllamaまたはOpenRouterです。DockerとDocker Compose、ローカルで稼働するOllamaがQuick Startの要件です。クラウドAPIキーは任意です。

## 実行条件

- READMEのQuick Startは、リポジトリをcloneし、必要なら.envにクラウドAPIキーを設定し、make pull-modelsでモデルを取得してmake upで起動する手順です。アプリ起動後、左上のサイドバーで先にプロジェクトを作成するとキャンバスと生成画面が有効になります。READMEはポート3000（アプリ）と7001（バックエンドAPI）を記載し、認証がないためインターネットへ公開しないよう注意しています。記載された手順の実用性・再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) `git clone https://github.com/iohelder/openstitch`、2) `cd openstitch`、3) `.env.example`を`.env`にコピー（クラウドAPIキーは任意）、4) `make pull-models`、5) `make up`、6) アプリでプロジェクトを作成。スケッチからの生成は、キャンバスでラフなワイヤーフレームを描き、Visionモデルに入力する方法がREADMEに示されています。

## 変更履歴

- 2026-12-07: 初回登録

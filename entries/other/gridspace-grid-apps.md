---
name: "Grid.Space Applications (Kiri:Moto / Mesh:Tool)"
genre: "other"
url: "https://github.com/GridSpace/grid-apps"
repo: "GridSpace/grid-apps"
license: "MIT"
stars: 965
language: "JavaScript"
created: "2017-04-18"
updated: "2026-12-23"
forks: 239
open_issues: 150
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 68999
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/everyonebpup/status/2135761279956447303"]
fetched_at: "2026-12-24T03:34:35.948828+00:00"
---

# Grid.Space Applications (Kiri:Moto / Mesh:Tool)

## 出来ること

- READMEでは、Kiri:Motoを3Dプリンター、CNCミル、レーザーカッター向けのブラウザベースのスライサー、Mesh:Toolをブラウザベースのメッシュ修復・編集ツールと説明している。Kiri:MotoのスライスおよびG-code生成機能を非同期実行するJavaScript APIと、iframe内のKiri:Motoを制御するメッセージングAPIも案内されている。

## 目的・背景

- READMEによると、Kiri:MotoとMesh:Toolは無料でオープンソースとして公開されている。プロジェクトは13年以上開発されてきたと記載されている。

## 依存関係

- READMEに開発時の具体的な依存関係の一覧はない。ローカル開発手順ではNode.js関連のnpmコマンドを使用し、Dockerによる起動方法も記載されている。

## 実行条件

- READMEには、HTML5ブラウザーで使えるウェブアプリとElectronデスクトップビルドが案内されている。Linux x86のAppImageはfuseのインストール、実行権限の付与、`--no-sandbox`付き起動手順が示されている。WindowsとMacのバイナリは署名されていないと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ウェブ版はREADME掲載のKiri:MotoまたはMesh:Toolのリンクを開く。開発用にはリポジトリを取得し、`npm run setup`の後にNode.jsなら`npm run dev`、Electronなら`npm run start`を実行する手順が記載されている。

## 変更履歴

- 2026-12-24: 初回登録

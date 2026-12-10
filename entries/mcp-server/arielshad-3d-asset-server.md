---
name: "3d-asset-server"
genre: "mcp-server"
url: "https://github.com/arielshad/3d-asset-server"
repo: "arielshad/3d-asset-server"
license: "Apache-2.0"
stars: 360
language: "TypeScript"
created: "2026-10-04"
updated: "2026-12-09"
forks: 33
open_issues: 2
commits_30d: 92
commit_cadence: "daily"
commits_90d: 100
size_kb: 2318
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載内容と手順は独立に動作確認していない。検索・取得の可否は各配布元の制限やサイト変更の影響を受ける。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/hsianghui/status/2130975982786130175"]
fetched_at: "2026-12-10T13:21:57.950149+00:00"
---

# 3d-asset-server

## 出来ること

- 公式READMEによると、28の3Dアセットサイトをまとめて検索し、モデル、PBRテクスチャ、HDRIなどを探せる。ブラウザー、REST API、CLI、MCPから利用できる。検索結果にはライセンス情報が示され、ソースによってはファイルを直接ダウンロードできる。

## 目的・背景

- 複数の3Dアセット配布元を横断して検索し、アセット候補とライセンス情報を一か所で確認するためのサーバー。READMEは、ボットアクセスを遮断するサイトについては、そのサイト内の検索リンクを返すと説明している。

## 依存関係

- READMEのQuick startはNode.js 20以上を要求し、npm install、npm run buildを案内している。Dockerイメージを使う方法も記載されている。

## 実行条件

- README記載のNode.js手順では、リポジトリを取得して依存関係をインストール・ビルド後、npm startでWeb UI・HTTP API・MCPを起動する。stdio経由のMCPはnode dist/cli.js mcpで起動する。Dockerの場合は公式のGHCRイメージをポート8787に公開して起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick start: 1) git clone https://github.com/arielshad/3d-asset-server.git 2) cd 3d-asset-server 3) npm install 4) npm run build 5) npm start。CLI検索例はnode dist/cli.js search "low poly tree" --type model --free。README記載の前提はNode.js 20以上。

## 変更履歴

- 2026-12-10: 初回登録

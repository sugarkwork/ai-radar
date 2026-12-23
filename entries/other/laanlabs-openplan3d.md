---
name: "openPlan3D"
genre: "other"
url: "https://github.com/laanlabs/openPlan3D"
repo: "laanlabs/openPlan3D"
stars: 425
forks: 157
open_issues: 5
size_kb: 35180
language: "TypeScript"
created: "2026-02-11"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2122864869359939656"]
fetched_at: "2026-12-23T09:29:24.881466+00:00"
---

# openPlan3D

## 出来ること

- READMEによると、2Dで壁を配置し、自動スナップと角度制約を利用できる。壁から部屋を自動検出し、家具の3D表示や一人称での歩行確認ができる。Apple RoomPlanのスキャンを新規プロジェクトとして取り込むか、既存の間取りに追加できる。PDFはタイトルブロック付きで出力できる。

## 目的・背景

- ブラウザーで間取りを作成し、立体表示で確認するためのオープンソースエディター。READMEではアカウント不要、サーバー依存なし、プロジェクトは端末に保存されると説明している。

## 依存関係

- ローカル実行にはNode.js 24とnpmを使用する。リポジトリ取得にはGitを使用する。

## 実行条件

- ホスト版は https://app.openplan3d.com/ 。READMEではインストール不要とされる。ローカル開発ではNode.js 24を使用する。物理iPhone/iPadでの操作やSafari実機確認には別途検証が必要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ホスト版を開き、2Dで壁を配置する。Tabで3D表示を切り替える。必要に応じてWalkthrough modeを使い、PDFをエクスポートする。ローカルで起動する場合は `git clone https://github.com/laanlabs/openPlan3D.git`、`cd openPlan3D`、`npm ci`、`npm run dev` の順に実行する。

## 変更履歴

- 2026-12-23: 初回登録

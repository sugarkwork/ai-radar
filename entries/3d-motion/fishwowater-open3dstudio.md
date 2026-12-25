---
name: "Open3DStudio"
genre: "3d-motion"
url: "https://github.com/FishWoWater/Open3DStudio"
repo: "FishWoWater/Open3DStudio"
stars: 94
forks: 17
open_issues: 2
size_kb: 136654
language: "TypeScript"
created: "2025-07-14"
updated: "2026-01-18"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2136069391892766844"]
fetched_at: "2026-12-25T01:20:10.171558+00:00"
---

# Open3DStudio

## 出来ること

- テキスト・画像からのメッシュ生成とペイント、メッシュ分割、パーツ補完、自動リグ、リトポロジー、UV展開、メッシュ編集に対応するとREADMEは説明する。前のタスクのメッシュを次の入力に再利用できる。GLB・OBJ・FBXのサポート、ワイヤーフレームや骨格の表示、タスク履歴も記載されている。利用可能なモデルはAPIバックエンドに依存する。

## 目的・背景

- 3DAIGC-APIと連携するセルフホスト型の3D制作アプリ。生成から編集までの処理をローカルに配置する構成を作者が説明している。

## 依存関係

- 3DAIGC-APIのバックエンドを自分のマシンまたはサーバーに配置する必要がある。開発手順ではnpmを使用し、デスクトップ版にはElectronの記載がある。

## 実行条件

- READMEの対応プラットフォーム表記はmacOS・Windows・Web。WebデモでもAPIバックエンドの配置が必要。匿名モードでは全クライアントが全ジョブを閲覧でき、ユーザーモードでは登録とログインが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのディレクトリで `npm install --legacy-peer-deps`、続いて `npm run dev` を実行する。READMEによるとデスクトップ版はElectronが自動起動する。処理には別途配置したAPIバックエンドを使用する。

## 変更履歴

- 2026-12-25: 初回登録

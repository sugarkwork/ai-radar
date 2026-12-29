---
name: "CONNECT AI Blender"
genre: "3d-motion"
url: "https://github.com/wonseokjung/connect-ai-blender"
repo: "wonseokjung/connect-ai-blender"
license: "MIT"
stars: 3
forks: 27
open_issues: 0
size_kb: 32187
language: "Python"
created: "2026-11-21"
updated: "2026-12-26"
archived: false
commits_30d: 13
commits_90d: 19
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2130361776005152837"]
fetched_at: "2026-12-29T01:54:37.920489+00:00"
---

# CONNECT AI Blender

## 出来ること

- Blenderのレシピ60種を使い、照明、カメラ移動、マテリアル、Geometry Nodes、3Dテキスト、物理演算などを含むショットをJSONで組み立てる。READMEでは、例やコミュニティ作品からベースを選ぶか、新しい候補を探し、ショットを構築・検証してドラフトを作成し、16:9と9:16でレンダーする流れを案内している。フレーム検査などの効果はREADMEに記載された作者の説明。

## 目的・背景

- 既存のBlenderを呼び出し、共通のショット形式とレシピを介して映像制作を組み立てるためのキット。READMEは、Blenderを新たに実装したりアドオンを追加したりする方式ではなく、インストール済みBlenderを使うと説明している。

## 依存関係

- Blenderは利用者が別途インストールする。GitHubからインストールするコマンドにはGitが必要。任意で、開いているBlenderとの連携にMCP for Blenderを使う。

## 実行条件

- README記載の導入・実行方法は `npx --allow-git=root github:wonseokjung/connect-ai-blender install` および `demo`。GitHubから取得するためGitが必要。Blenderをバックグラウンドで起動する方法（`blender -b`）と、MCP経由で開いているBlenderを使う方法が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx --allow-git=root github:wonseokjung/connect-ai-blender install` でエージェント向け設定とローカルランタイムを導入する。
2. 新しいチャットで作りたいショットを文章で指示する。
3. 例を試す場合は `npx --allow-git=root github:wonseokjung/connect-ai-blender demo`。既存ショットを複製して編集する手順や、`render <folder> --draft` によるドラフト手順もREADMEに掲載されている。

## 変更履歴

- 2026-12-29: 初回登録

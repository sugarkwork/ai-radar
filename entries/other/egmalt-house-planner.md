---
name: "House Planner"
genre: "other"
url: "https://github.com/egmalt/house-planner"
repo: "egmalt/house-planner"
license: "MIT"
stars: 441
language: "TypeScript"
created: "2026-10-01"
updated: "2026-10-01"
forks: 48
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 6914
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dogahack/status/2136613277018812875"]
fetched_at: "2026-12-26T06:49:03.730716+00:00"
---

# House Planner

## 出来ること

- ミリメートル単位の実寸2D間取りを作成し、壁・ドア・窓・家具などを配置できます。3DではModel表示と、壁材・外装仕上げに応じたMaterials表示を選べます。衛生・電気・給水・床暖房の各ネットワークを編集し、間取りとネットワークから数量を計算して、JSON価格カタログに基づく資材見積もりを作成できます。README記載の機能説明であり、個別環境での動作や計算精度は未確認です。

## 目的・背景

- 個人住宅の間取り、3Dプレビュー、敷地情報、設備ネットワーク、資材見積もりを自分のPHPホスティングに保存して扱うセルフホスト型プランナーです。作者はhomedesignsai.proを運営するチームと記載されています。

## 依存関係

- 開発モードはNode.js 22とPHP 8.1以上が必要です。セルフホスト時はローカルでnpm ciとnpm run buildを実行し、PHP APIを含むdistを配置します。READMEでは共有ホスティングにPHP 8.1以上とApacheまたはLiteSpeedのmod_rewriteを挙げています。Petrovichカート機能にはPHP curl拡張が必要です。

## 実行条件

- Docker構成またはPHP対応ホスティングでセルフホストできます。開発モードではPHP APIとViteを別々に起動します。README記載のライブデモはログイン不要の共有コピーで、1時間ごとにリセットされるとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発モードはリポジトリを取得後、Node.js 22とPHP 8.1以上を用意し、npm iを実行します。別々のターミナルでnpm run dev:apiとnpm run devを起動し、表示されたローカルURLを開いてパスワードを設定します。Dockerの場合はgit clone後、リポジトリ内でdocker compose up -d --buildを実行します。

## 変更履歴

- 2026-12-26: 初回登録

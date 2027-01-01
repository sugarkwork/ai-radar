---
name: "昆虫世界 (insect-world)"
genre: "3d-motion"
url: "https://github.com/xr843/insect-world"
repo: "xr843/insect-world"
license: "MIT"
stars: 830
language: "TypeScript"
created: "2026-08-06"
updated: "2026-10-17"
forks: 76
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 13909
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、解説内容のうち49種は未校閲で、全内容が昆虫学専門家による再確認を受けていない。図鑑内容の参照資料として使う場合は各ページの出典・校閲状況を確認すること。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126224514438828541"]
fetched_at: "2027-01-01T05:00:45.617518+00:00"
---

# 昆虫世界 (insect-world)

## 出来ること

- ブラウザーで63種・14目の昆虫を表示し、ドラッグで回転、スクロールで拡大縮小、色付きの標注点から部位の説明を開ける。部位へのフォーカス、矢状面の剖切、外骨格の半透明表示、種の比較、部位にカメラを移動する段階式解説、解説付きクイズを備える。READMEは、各種の形状がTypeScriptコードから実行時に生成され、リポジトリにモデルファイルがないと説明している。

## 目的・背景

- 昆虫の形状をパラメーター化してブラウザー上で生成する3D図鑑。READMEでは、昆虫の体節や付属肢、翅脈などの構造をコードで表現し、物種ごとに寸法と配色を記述する設計と説明している。解説本文はAI執筆とされ、README記載時点で14種は文献に照らして部分的に校閲済み、残る49種は未校閲。全内容が昆虫学専門家による再確認を受けていない。

## 依存関係

- README記載の実行・開発依存はNode.js 22.13以降。画面はThree.jsを中心に構成され、Cloudflare Pagesで静的ホスティングし、言語振り分けと訂正投稿にPages Functions、フィードバック保存にD1を使用すると説明されている。

## 実行条件

- Node.js 22.13以降が必要。開発サーバーは`npm install`後に`npm run dev`で起動する。ブラウザー検査には初回のみ`npx playwright install chromium`が必要。READMEにはLinux、Windows、macOS別の対応状況は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してNode.js 22.13以降の環境で`npm install`、続けて`npm run dev`を実行する。利用時は左欄で昆虫を選択し、ドラッグで回転、スクロールで拡大縮小、標注点をクリックして部位説明を開く。

## 変更履歴

- 2027-01-01: 初回登録

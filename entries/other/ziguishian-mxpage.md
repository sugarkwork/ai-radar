---
name: "MxPage"
genre: "other"
url: "https://github.com/ziguishian/MxPage"
repo: "ziguishian/MxPage"
license: "MIT"
stars: 619
language: "TypeScript"
created: "2026-01-13"
updated: "2026-12-02"
forks: 139
open_issues: 3
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 36
size_kb: 63200
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/beautysheep1/status/2138396208955613534"]
fetched_at: "2026-12-31T12:27:07.437746+00:00"
---

# MxPage

## 出来ること

- 商品参考画像と既知の商品情報から、商品主图、分镜付き详情页画像、小红书图文を作成できる。既存の商品画像の多言語翻訳、画像編集、分图ZIPや详情长图の出力にも対応するとREADMEに記載。プラットフォーム別の内容・视觉制作を支援するが、商城网站の出力やプラットフォームへの自動投稿は行わない。

## 目的・背景

- 電商運営者、越境販売者、デザイナー、自部署チーム向けの商品画像制作ワーク台。素材の企画から生成・編集・翻訳・納品までを扱う。

## 依存関係

- モデル呼び出しには利用者自身のAPIアカウントが必要で、モデル利用料は別途発生する。テキスト・画像モデルなどの接続先はOpenAI互換サービス等。

## 実行条件

- WindowsおよびmacOSのデスクトップ版、またはローカル自部署に対応。ソース実行にはGit、Node.js 24、npmが必要。デスクトップ版はNode.jsの個別インストール不要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gitで取得後、ソース実行では `npm ci`、`.env.example` を `.env` にコピーして `APP_SECRET` を設定し、`npm run prisma:generate`、`npm run prisma:migrate`、`npm run docs:sync`、`npm run dev` を実行する。初回にアプリのAPI設定へ自分のOpenAI互換サービスURLとAPI Keyを入力し、モデル接続を確認する。

## 変更履歴

- 2026-12-31: 初回登録

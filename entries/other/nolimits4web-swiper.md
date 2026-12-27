---
name: "Swiper"
genre: "other"
url: "https://github.com/nolimits4web/swiper"
repo: "nolimits4web/swiper"
license: "MIT"
stars: 41932
language: "TypeScript"
created: "2012-03-14"
updated: "2026-12-02"
forks: 9569
open_issues: 265
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 41
size_kb: 84760
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEのスポンサー欄に、Swiperと無関係なオンラインカジノ等のリンクが複数掲載されている。 READMEにはNode.jsの対応バージョンや依存パッケージのバージョン指定が見当たらず、実行条件の詳細は不明。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/naka_1717/status/2131682974487765153"]
fetched_at: "2026-12-27T12:21:23.934699+00:00"
---

# Swiper

## 出来ること

- モバイル向けのタッチスライダーを作成できる。READMEには、ページネーション・ナビゲーション・スクロールバー、ループ・自動再生、キーボード・マウスホイール操作、複数行レイアウト、遅延読み込み、仮想スライド、RTL、ブレークポイント設定、アクセシビリティ対応などが記載されている。

## 目的・背景

- READMEでは、モバイルサイト、モバイルWebアプリ、モバイルネイティブ／ハイブリッドアプリ向けのスライダーと説明されている。すべてのプラットフォームとの互換性を意図せず、モダンなアプリやプラットフォームに焦点を当てるとしている。

## 依存関係

- READMEによると、SwiperはjQueryなどのJavaScriptライブラリを必要とせず、jQueryやZeptoなどと併用できる。開発ビルドにはリポジトリのルートで `npm install` を実行する手順がある。依存パッケージの詳細はREADME本文から確認できない。

## 実行条件

- READMEは本番利用に `dist/` 内のJavaScriptとCSSを使うよう案内している。開発ビルドは `npm install` の後に `npm run build`、本番ビルドは `npm run build:prod`。デモは `npm run core`、`npm run react`、`npm run vue` で起動する。Node.jsのバージョン要件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、プロジェクトのルートで `npm install` を実行し、その後 `npm run build` で開発ビルドを作成する。生成物は `dist/` に置かれる。本番利用では `dist/` のJS・CSSを使う。

## 変更履歴

- 2026-12-27: 初回登録

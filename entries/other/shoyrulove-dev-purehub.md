---
name: "PureHub"
genre: "other"
url: "https://github.com/shoyrulove-dev/PureHub"
repo: "shoyrulove-dev/PureHub"
license: "MIT"
stars: 516
language: "Kotlin"
created: "2026-07-12"
updated: "2026-12-17"
forks: 15
open_issues: 1
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 83823
archived: false
flags: ["unverified"]
risk_notes: "ベータ版。AndroidはGoogle PlayのクローズドテストまたはGitHub Releasesのプレビュー版として案内されている。機能によってカメラ、マイク、モーションセンサー、ストレージ、位置情報の権限や端末機能に依存し、利用可否・精度はブラウザーや端末で異なる。Password Vaultは実験的で、独立したセキュリティ監査完了を意味しない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2133171533442908512"]
fetched_at: "2026-12-25T22:23:39.841670+00:00"
---

# PureHub

## 出来ること

- AndroidとWeb/PWAで利用する26種のミニアプリを提供。READMEには、OCR、QRコードの読み取り・作成、PDF、コンパス、水平器、騒音計、単位変換、Wi-Fi分析、パスワード保管、ファイル操作、画面録画、家計管理、ポモドーロなどが挙げられている。

## 目的・背景

- 単機能アプリを複数インストールする代わりに、広告や追跡を抑えたユーティリティを一貫したUIにまとめることを目的としている、とREADMEは説明する。ローカル処理・端末内保存を優先し、AndroidリリースビルドではINTERNET権限を除く設計と記載されている。

## 依存関係

- Web/PWAはReact 19、TypeScript、Vite、Tailwind CSS。AndroidはKotlin、Jetpack Compose、CameraX、Room、ZXing、ML Kit/Tesseract flavors。ツールによってカメラ、マイク、モーションセンサー、ストレージ、位置情報へのアクセスが必要になる場合がある。

## 実行条件

- Android 8.0以降。Web/PWAはブラウザーで利用可能。AndroidアプリはGoogle Playのクローズドテストで案内され、署名済みプレビュー版はGitHub Releasesでも公開されるとREADMEに記載。ブラウザー・端末の機能によって一部ツールの利用可否や精度が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web/PWAはREADMEの「Open the web app」またはツール一覧から利用する。AndroidはGoogle Playのクローズドテストに参加するか、GitHub Releasesのプレビュー版を確認する。OCR Studioはカメラページを編集可能なテキストや検索可能PDFにする用途として案内されている。

## 変更履歴

- 2026-12-25: 初回登録

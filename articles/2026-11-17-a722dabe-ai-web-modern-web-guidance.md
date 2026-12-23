---
name: "AIが時代遅れのWebサイトを書くのを防ぐスキル「Modern Web Guidance」が安定版に"
genre: "article"
url: "https://forest.watch.impress.co.jp/docs/news/2156904.html"
published: "2026-11-17"
author: "樽井 秀人"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:48:16.719218+00:00"
---

# AIが時代遅れのWebサイトを書くのを防ぐスキル「Modern Web Guidance」が安定版に

## テーマ

- コーディングエージェントにWeb標準の実装指針とブラウザー互換性情報を提供するModern Web Guidance v1.0の紹介。プロジェクトのディレクトリで `npx modern-web-guidance@latest install` を実行する。既存導入環境では `npx modern-web-guidance@latest update` で更新する。公式READMEではCLIにNode.js 22以降が必要とされる。

## 著者の主張

- 著者は、既存のHTML、CSS、JavaScript、package.jsonを解析して近代化の候補を提案できると紹介している。初期の解析対象は静的に検出できる一部のパターン。Chrome DevTools for agentsとの併用によって動作や性能を検証する流れも紹介する。

## 裏取り・注意点

- unverified。実用性・再現性は未確認。公式READMEでインストール、検索、legacy-scanの手順を確認した。コードは原則Apache 2.0、guides/の文書はCC BY 4.0。CLIは利用統計を収集し、`--telemetry=false` で無効化できる。改善効果は公式側の説明に基づき、個別プロジェクトでの性能向上を保証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 窓の杜 https://forest.watch.impress.co.jp/docs/news/2156904.html
Chrome公式発表 https://developer.chrome.com/blog/modern-web-guidance-v1
公式導入ガイド https://developer.chrome.com/docs/modern-web-guidance/get-started
公式README https://github.com/GoogleChrome/modern-web-guidance/blob/main/README.md

## 変更履歴

- 2026-12-23: 初回登録

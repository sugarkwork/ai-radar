---
name: "Canvas Confetti"
genre: "other"
url: "https://github.com/catdad/canvas-confetti"
repo: "catdad/canvas-confetti"
stars: 12882
forks: 476
open_issues: 46
size_kb: 317
language: "JavaScript"
created: "2018-01-26"
updated: "2025-10-25"
archived: false
license: "ISC"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2134967386491253160"]
fetched_at: "2026-12-21T12:57:44.111724+00:00"
---

# Canvas Confetti

## 出来ること

- 紙吹雪を表示する。粒子数、発射角度、速度、重力、色、形状、発射位置を設定できる。SVGパスやテキストから独自の形状を作成できる。

## 目的・背景

- Webページに紙吹雪の演出を追加するライブラリ。READMEでは、動きを抑える設定を希望する利用者向けに disableForReducedMotion を案内している。既定値は false。

## 依存関係

- npmまたはCDNで導入できる。SVGパスによる形状には Path2D 対応ブラウザーが必要。Promise が利用できない環境では confetti() は null を返す。

## 実行条件

- ブラウザー用。npm版はクライアント側のビルドで使用し、Node.jsでは実行できないとREADMEに記載されている。CDN版は window.confetti を公開する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install --save canvas-confetti` を実行する。
2. クライアント側コードで `const confetti = require('canvas-confetti');` と読み込む。
3. `confetti({ particleCount: 100, spread: 70, disableForReducedMotion: true });` を呼び出す。

## 変更履歴

- 2026-12-22: 初回登録

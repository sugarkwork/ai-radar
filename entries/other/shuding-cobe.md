---
name: "cobe"
genre: "other"
url: "https://github.com/shuding/cobe"
repo: "shuding/cobe"
license: "MIT"
stars: 6159
language: "TypeScript"
created: "2021-11-18"
updated: "2026-12-15"
forks: 368
open_issues: 43
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 34828
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/naka_1717/status/2132407750667702420"]
fetched_at: "2026-12-26T21:14:17.887502+00:00"
---

# cobe

## 出来ること

- HTML canvasに地球儀を描画し、マーカーや地点間の弧を追加できる。`flatten`で球体から平面地図へ変形でき、マーカーや弧も追従する。READMEはDOM要素をバインド可能なマーカーとして使えること、CSS遷移・アニメーション・フィルター・インタラクションが機能すると説明している。

## 目的・背景

- Webページに地球儀や平面地図を表示し、地点や地点間のつながりを視覚化するためのライブラリ。READMEは「高性能、依存関係なし、約6KB」と説明しているが、実際の性能やサイズは独立確認していない。

## 依存関係

- READMEは依存関係なしと記載している。

## 実行条件

- READMEのQuick StartはHTML canvasとJavaScriptのimportを使う。具体的なNode.js、ブラウザー、OSの対応条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- canvas要素を用意し、`import createGlobe from 'cobe'`で読み込む。`createGlobe(canvas, options)`にcanvasと設定を渡す。`markers`には`location`と`size`、`arcs`には`from`と`to`を指定できる。`onRender`で毎フレームの状態を更新し、終了時は`globe.destroy()`を呼ぶ。

## 変更履歴

- 2026-12-26: 初回登録

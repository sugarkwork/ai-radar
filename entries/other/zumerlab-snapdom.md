---
name: "SnapDOM"
genre: "other"
url: "https://github.com/zumerlab/snapdom"
repo: "zumerlab/snapdom"
license: "MIT"
stars: 8278
language: "JavaScript"
created: "2025-04-27"
updated: "2026-12-17"
forks: 319
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 45018
archived: false
flags: ["unverified"]
risk_notes: "READMEは英語と簡体字中国語へのリンクを掲載していますが、機能の日本語対応は確認できません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/AKhomssi/status/2134017607212917133"]
fetched_at: "2026-12-19T02:30:51.665694+00:00"
---

# SnapDOM

## 出来ること

- ブラウザーで描画済みのDOM要素をキャプチャし、PNG、SVG、canvasなどへ出力するJavaScriptライブラリです。公式プラグインにより、HTML、PDF、GIF、動画、編集可能なベクター形式、エージェント向けコンテキストなども扱えるとREADMEは説明しています。

## 目的・背景

- カード、チャート、請求書、ダッシュボードなどの画面要素を画像やデータとして再利用・保存する用途を示しています。速度や描画忠実度に関する説明はREADME上の作者の主張です。

## 依存関係

- コアには依存関係がないとREADMEに記載されています。プラグインを使う場合は別途対応パッケージの導入が必要です。

## 実行条件

- ブラウザーのページ内で実行するJavaScriptライブラリです。READMEには `npm i @zumer/snapdom` での導入例とES moduleの使用例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm i @zumer/snapdom` で導入し、`import { snapdom } from '@zumer/snapdom';` として読み込みます。`document.querySelector('#card')` で対象要素を取得し、`await snapdom.toPng(card)` でPNG画像を作成できます。

## 変更履歴

- 2026-12-19: 初回登録

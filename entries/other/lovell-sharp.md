---
name: "sharp"
genre: "other"
url: "https://github.com/lovell/sharp"
repo: "lovell/sharp"
license: "Apache-2.0"
stars: 32877
language: "JavaScript"
created: "2013-08-19"
updated: "2026-11-28"
forks: 1457
open_issues: 122
commits_30d: 30
commit_cadence: "daily"
commits_90d: 81
size_kb: 60859
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:41:17.415540+00:00"
---

# sharp

## 出来ること

- 一般的な画像形式をJPEG、PNG、WebP、GIF、AVIFなどへ変換し、サイズ変更できます。回転、領域の切り抜き、画像合成、ガンマ補正にも対応するとREADMEに記載されています。READMEの例では、入力画像を幅320・高さ240にリサイズしてWebPファイルへ出力しています。

## 目的・背景

- 大きな画像を、Web向けに小さくしたり寸法を調整したりする用途を想定したNode-APIモジュールです。READMEはlibvipsを利用し、色空間、埋め込みICCプロファイル、アルファ透過を扱うと説明しています。速度比較はREADMEに記載されたプロジェクト側の主張です。

## 依存関係

- READMEによると、libvipsを利用します。多くのmacOS、Windows、Linux環境では追加のインストールやランタイム依存関係は不要とされています。

## 実行条件

- Node-API v9対応のJavaScriptランタイムが必要です。READMEではNode.js 20.9.0以降、Deno、Bunを例示しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install sharp`で導入し、JavaScriptで`import sharp from 'sharp'`（またはCommonJSの`require('sharp')`）を使います。例では`sharp(inputBuffer).resize({ width: 320, height: 240 }).toFile('output.webp', ...)`でリサイズして出力します。

## 変更履歴

- 2026-12-04: 初回登録

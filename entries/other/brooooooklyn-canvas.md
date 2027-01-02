---
name: "@napi-rs/canvas"
genre: "other"
url: "https://github.com/Brooooooklyn/canvas"
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載を確認できないため、利用条件は不明。投稿にある「タイトルと日付から表紙を作る」という具体例はREADMEでは確認できず、投稿者の説明として扱う。 GitHub APIでライセンスを確認できていません。"
repo: "Brooooooklyn/canvas"
stars: 2393
forks: 111
open_issues: 82
size_kb: 82687
language: "TypeScript"
created: "2020-08-30"
updated: "2027-01-01"
archived: false
license: "unknown"
commits_30d: 8
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/okapi_fukugyo/status/2138830594192928831"]
fetched_at: "2027-01-02T03:07:33.363653+00:00"
---

# @napi-rs/canvas

## 出来ること

- Node.jsからSkiaのCanvas APIを使って図形や画像を描画し、PNGなどの画像形式に出力できる。公式READMEにはCanvasを作成して図形を描画し、`canvas.encode('png')`でPNGデータを作成してファイルに保存する例がある。

## 目的・背景

- Node.js向けのGoogle Skiaバインディング。投稿者は告知用表紙のPNG作成例を挙げているが、タイトルと日付を入力して自動生成する機能がREADMEに記載されているわけではない。

## 依存関係

- npmまたはyarnで`@napi-rs/canvas`を追加する。READMEは「0 System dependencies!」と説明している。

## 実行条件

- Node.js向けパッケージ。READMEにはLinux、macOS、armv7などのCPU・OS条件と、glibc 2.18以上の要件が記載されている。Linux armv7の一部旧バージョンには異なるglibc要件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install @napi-rs/canvas`を実行する。2. `createCanvas(width, height)`でCanvasを作り、`getContext('2d')`から図形や文字などを描画する。3. `await canvas.encode('png')`でPNGデータを作り、Node.jsのファイル書き込みAPIで保存する。

## 変更履歴

- 2027-01-02: 初回登録

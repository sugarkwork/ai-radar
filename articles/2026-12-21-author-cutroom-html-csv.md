---
name: "cutroomで動画レビュー用HTMLを作成し、タイムコード付き修正メモをCSVで受け取る"
genre: "article"
url: "https://vfx-desk.com/articles/cutroom-review-html"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事で確認したのはREADMEとコードの記述までで、ページ操作やCSV書き出しの実用・再現性は未確認。日本語メモのCSVをExcelで文字化けせず開けるかも未確認。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136349907024060661"]
fetched_at: "2026-12-25T12:20:23.062883+00:00"
---

# cutroomで動画レビュー用HTMLを作成し、タイムコード付き修正メモをCSVで受け取る

## テーマ

- 動画1本からレビュー用HTMLを作成し、クライアントがタイムコード付きメモを記入してCSVで返すPython CLIツール cutroom の使い方と制約を解説する記事。

## 著者の主張

- 記事は、READMEに基づく使い方として `pipx install git+https://github.com/krisnaaroraa-cpu/cutroom.git` で導入し、`cutroom cut_v3.mp4` のように実行してレビューHTMLを作る手順を紹介する。ページでは停止位置にメモを付け、タイムコード一覧から該当箇所へ移動し、CSVまたはテキストでメモを出力できるという。版ごとに動画ファイル名を変えると、ブラウザに残るメモの混在を避けやすいと説明している。記事中の機能・挙動の説明は作者のREADMEやコードに基づく。

## 裏取り・注意点

- 記事はREADMEとコードを調べた内容として、ffprobeがない場合のフレームレート扱い、出力先と動画への相対パス、同名動画でブラウザに前回のメモが残る可能性、ドロップフレームや長尺H.264でのコマ位置の制約を挙げる。記事自体に手順と注意点があるためナレッジ記事として採用。ページ操作とCSV出力は未実施で、実用・再現性は未確認。日本語メモのCSVをExcelで開いた際の表示も未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文および記事内で参照された krisnaaroraa-cpu/cutroom のREADME・コード。記事: https://vfx-desk.com/articles/cutroom-review-html

## 変更履歴

- 2026-12-25: 初回登録

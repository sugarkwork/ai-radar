---
name: "Pixel Grove"
genre: "link-asset"
url: "https://github.com/goemon-labs/pixel-grove"
repo: "goemon-labs/pixel-grove"
license: "CC0-1.0"
stars: 97
language: "JavaScript"
created: "2026-12-21"
updated: "2026-12-23"
forks: 12
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 144839
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・素材数・利用条件の記述を掲載。実際の動作や実用性は独立に検証していません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135696817996087605"]
fetched_at: "2026-12-23T18:32:12.832252+00:00"
---

# Pixel Grove

## 出来ること

- 公式READMEは、4,000テーマ×5スタイル（8-bit、16-bit、1-bit、Hi-Bit、Isometric）の計20,000点を掲げ、純JavaScript Canvasで12fpsアニメーションを描くと説明しています。Web図鑑からJavaScript、SVG、PNG（1x/2x/4x）、スプライトシート、GIF、HTMLの書き出しやダウンロードができるとの記載があります。これらはREADMEの説明で、独立した動作確認はしていません。

## 目的・背景

- 画像ファイルを同梱せずコードからピクセルアートを描画し、Webやゲームに利用する素材として提供するリポジトリです。作者はCC0 1.0で、帰属表示や通知なしに商用利用できると説明しています。

## 依存関係

- READMEは依存関係ゼロと説明しています。

## 実行条件

- READMEによると、ビルド手順は不要です。Web図鑑からスプライト関数をコピーして利用できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web図鑑 https://goemon-labs.github.io/pixel-grove/ でスプライトを選び、Copy JSで関数をコピーします。HTMLのscript内に関数を貼り付け、例のように `document.body.append(fox_16bit(0))` で描画し、`setInterval(() => fox_16bit(++frame), 1000 / 12)` で12fpsのフレーム更新を行います。ゲームループでは `ctx.drawImage(knight_16bit(frame), player.x, player.y)` とする例が掲載されています。

## 変更履歴

- 2026-12-23: 初回登録

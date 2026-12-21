---
name: "pixelmatch"
genre: "eval"
url: "https://github.com/mapbox/pixelmatch"
repo: "mapbox/pixelmatch"
stars: 7054
forks: 338
open_issues: 9
size_kb: 3223
language: "JavaScript"
created: "2015-10-13"
updated: "2026-11-24"
archived: false
license: "ISC"
commits_30d: 1
commits_90d: 9
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134789695469154686"]
fetched_at: "2026-12-21T03:19:52.151900+00:00"
---

# pixelmatch

## 出来ること

- 2枚の画像を比較し、差分ピクセル数を返して差分画像を書き出すJavaScriptライブラリ。READMEではアンチエイリアス検出、知覚的な色差、差分を局所領域ごとに数えるwindowSizeオプションが説明されている。CLIではPNG画像を比較できる。

## 目的・背景

- READMEによると、テストでスクリーンショットを比較する目的で作られた。投稿では視覚的な検証の手段としてリンクされているが、投稿にある複数エージェントの調整・レビュー工程が本リポジトリの機能であることは確認できない。

## 依存関係

- READMEは「has no dependencies」と説明している。Node.jsでPNGを読み書きする例では別途pngjsを使用している。

## 実行条件

- READMEではNode.jsとブラウザーの両方で利用できると説明されている。API入力はBuffer、Uint8ArrayまたはUint8ClampedArrayの画像データで、比較対象と出力画像は同じ幅・高さが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install pixelmatchで導入し、pixelmatch(img1, img2, output, width, height, {threshold: 0.1})を呼び出す。差分画像が不要ならoutputにnullを指定できる。CLIではpixelmatch image1.png image2.png [diff.png] [threshold] [includeAA]を実行する。これらは公式README掲載の手順であり、この確認では実行していない。

## 変更履歴

- 2026-12-21: 初回登録

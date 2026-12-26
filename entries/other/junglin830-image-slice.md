---
name: "image-slice"
genre: "other"
url: "https://github.com/junglin830/image-slice"
repo: "junglin830/image-slice"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-14"
updated: "2026-12-14"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 4
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132838101810868593"]
fetched_at: "2026-12-26T08:40:20.538110+00:00"
---

# image-slice

## 出来ること

- キャラクターシート、lineup、sprite sheetなどの複数セル画像について、背景色の空白帯を見つけて分割し、各セルを余白付きで自動切り抜きする。固定グリッドを推測せず、セル同士が接している場合は破損した切り抜きを避けるため処理を拒否するとREADMEに記載。白・灰色・スタジオ背景、および `--green` によるクロマキー緑背景に対応すると説明されている。

## 目的・背景

- セルの位置が固定グリッドから数ピクセルずれると、固定グリッド方式では画像を誤って切ることがあるため、セル間の空白帯を基準に分割する。セルが接触している場合は、より良い元画像を用意するようREADMEは案内している。

## 依存関係

- README記載のインストール依存は Pillow と NumPy（`pip install pillow numpy`）。

## 実行条件

- READMEには `python auto_slice.py sheet.png out/` のCLI例と、`python auto_slice.py sheet.png out/ --green` の緑背景用例がある。`--pad` は余白ピクセル数、`--min-cell` は最小セル寸法、`--thr` は内容として扱う色差の設定。Pythonの対応バージョンやOS要件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install pillow numpy` を実行し、`python auto_slice.py sheet.png out/` で入力画像を分割する。緑背景では `--green` を付ける。ライブラリとしては `from auto_slice import auto_slice; auto_slice("sheet.png", "out", green=False)` を使い、戻り値は `(cells, rows, cols)` とREADMEに記載。

## 変更履歴

- 2026-12-26: 初回登録

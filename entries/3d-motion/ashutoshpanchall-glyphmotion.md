---
name: "Glyphmotion"
genre: "3d-motion"
url: "https://github.com/Ashutoshpanchall/Glyphmotion"
repo: "Ashutoshpanchall/Glyphmotion"
stars: 8
forks: 0
open_issues: 0
size_kb: 13091
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/dextune/status/2134636183280132394"]
fetched_at: "2026-12-20T22:03:22.260584+00:00"
---

# Glyphmotion

## 出来ること

- JSONで文字セル、テキスト、パネル、映像効果を組み合わせ、ASCII風の動画を生成する。BPM指定や音声解析によるビート同期、MP4・GIF・WebP出力に対応するとREADMEは説明している。

## 目的・背景

- 製品紹介、リリース予告、データ解説、音楽ビジュアライザーなどのモーショングラフィックス制作向け。JSONの手編集、Pythonでの生成、AIエージェントによる仕様作成を想定している。

## 依存関係

- README記載の依存関係はPython、NumPy、Pillow、PATH上のffmpeg。

## 実行条件

- Python 3.9以上。doctorコマンドでffmpegとフォントを確認できると記載されている。ライセンスはMIT。OS固有の条件は添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/Ashutoshpanchall/Glyphmotion && cd Glyphmotion`
2. `pip install -e .`
3. `glyphmotion doctor`
4. `glyphmotion render examples/01_title_card.json -o hello.mp4`
5. 必要に応じて `glyphmotion sheet examples/02_product_launch.json` でプレビュー用の一覧画像を生成する。

## 変更履歴

- 2026-12-20: 初回登録

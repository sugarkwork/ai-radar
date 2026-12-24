---
name: "SpriteCalibrator"
genre: "other"
url: "https://github.com/SkybirdCity/sprite-calibrator"
repo: "SkybirdCity/sprite-calibrator"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1454
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2135993887302779119"]
fetched_at: "2026-12-24T09:44:04.417835+00:00"
---

# SpriteCalibrator

## 出来ること

- スプライトシートまたは個別フレーム画像を入力し、外周からのflood-fillで背景を除去しながら、キャラクターの共通スケールと torso/head/center の基準による位置合わせを行う。出力は透過ストリップで、比較GIFやCSS `steps()` keyframesも生成できる。

## 目的・背景

- 作者は、生成画像のフレーム間の位置ずれ、手を上げたフレームでキャラクターが縮む問題、白目や白い服まで背景として抜ける問題を解消する目的を説明している。これらの効果はREADMEに記載された作者の説明であり、独立した実測結果ではない。

## 依存関係

- READMEではPython 3.9以上とPillowのみを必要条件としている。

## 実行条件

- README記載の手順はリポジトリをcloneして `pip install -e .` を実行し、`sprite-calibrator` コマンドを使う。入力はスプライトシート画像またはフレーム画像のディレクトリ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/SkybirdCity/sprite-calibrator.git` を実行し、リポジトリに移動する。
2. `pip install -e .` を実行する。
3. `sprite-calibrator assets/demo-raw-sheet.png -o output/calibrated-strip.png --cols 3 --rows 2 --frame-size 320x360 --anchor torso --preview-gif output/comparison.gif --css` のように実行する。

## 変更履歴

- 2026-12-24: 初回登録

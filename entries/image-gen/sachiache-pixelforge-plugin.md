---
name: "PixelForge"
genre: "image-gen"
url: "https://github.com/SaChiaChe/pixelforge-plugin"
repo: "SaChiaChe/pixelforge-plugin"
license: "MIT"
stars: 14
language: "Python"
created: "2026-12-12"
updated: "2026-12-12"
forks: 1
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 254
archived: false
flags: ["unverified"]
risk_notes: "効果の説明と作例はREADME掲載者の主張であり、独立した実機検証は未確認。返信やスレッド全体の文脈も未取得。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132852932953391367"]
fetched_at: "2026-12-26T08:27:17.379888+00:00"
---

# PixelForge

## 出来ること

- READMEでは、AI画像や写真を指定サイズのピクセル画像へ変換するCLI、プリセット・パレット・ディザリングの指定、スプライトシートのフレーム分割、画像へのピクセル編集を説明している。例として `convert photo.jpg -o gb_64.png --preset photo --fit 64x64 --palette gameboy --dither bayer4`、`slice walk_raw.png --cols 4 --rows 1 --frame-size 32x32` を掲載。細部の保持や色縁の除去などの効果はREADMEの説明で、独立検証は未確認。

## 目的・背景

- READMEは、ピクセルアート風の高解像度画像を単純に縮小すると、ピクセル寸法の不揃いやぼけ、色縁が生じるという課題を挙げ、正確なキャンバス寸法への変換やパレット処理などを案内している。

## 依存関係

- READMEはPython 3.10以上、uvによる実行、または `pip install -e .` によるローカルCLI導入を案内している。個別のPythonパッケージ依存関係は、提供されたREADME本文では確認できない。

## 実行条件

- README記載の実行方法は、uvを使う方法、Python 3.10以上でスクリプトを実行する方法、ローカルCLIとしてインストールする方法。Python実行例はWindows・macOS・Linux向けに示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリをAntigravityのプラグインディレクトリへ配置するか、`agy plugin install https://github.com/SaChiaChe/pixelforge-plugin` で導入する。Pythonから使う場合は `uv run skills/pixelforge/scripts/run.py doctor` を実行し、画像変換は `python3 skills/pixelforge/scripts/run.py convert 入力画像 -o 出力.png --fit 32x32` のように指定する。

## 変更履歴

- 2026-12-26: 初回登録

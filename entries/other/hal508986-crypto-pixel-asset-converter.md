---
name: "pixel-Asset-converter"
genre: "other"
url: "https://github.com/hal508986-crypto/pixel-Asset-converter"
repo: "hal508986-crypto/pixel-Asset-converter"
license: "MIT"
stars: 72
language: "Python"
created: "2026-08-22"
updated: "2026-10-01"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 18
size_kb: 582159
archived: false
flags: ["unverified"]
risk_notes: "READMEはReview versionと説明しており、実験中・未確定・変更予定の機能を含みます。実用性と再現性は独立に確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122260891894755422"]
fetched_at: "2026-12-21T19:54:36.759228+00:00"
---

# pixel-Asset-converter

## 出来ること

- READMEによると、単体画像を64×64または128×128のタイル・オブジェクト画像へ変換し、高解像度MAPを周辺コンテキストと共有パレット付きの64×64タイルへ変換できます。また、画像生成モデルや重みは同梱せず、生成済み画像を入力として処理します。

## 目的・背景

- READMEは、高解像度の画像素材をSRPGで扱いやすいピクセルアートへ変換するツールと説明しています。入力画像の解析、領域・境界の整理、減色、リサイズ、検証、書き出しを行う決定論的なPythonツールとされています（READMEの説明であり、独立実測ではありません）。

## 依存関係

- README記載の前提はPython 3.10以上とPNG/JPEG/WebP形式の入力画像です。GUI利用時は追加依存のPySide6が必要です。

## 実行条件

- READMEにWindows向けのPython Launcherを使ったセットアップ手順があります。他環境では`py -3.10`を`python`などに読み替えるよう記載されています。CLIコマンドは`pixel-tile`、モジュール起動は`python -m pixel_tile_compiler`です。GUIの画面・設定・メッセージは日本語のみで、英語UIは提供されないとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: GUIの画面、ボタン、設定項目、メッセージは日本語のみ。英語UIは提供されない。これはGUI表示言語についての記載であり、画像内の文字や入力・出力の自然言語対応を示すものではありません。（出典: https://github.com/hal508986-crypto/pixel-Asset-converter）

## 最短手順

- READMEのWindows向け手順: `py -3.10 -m venv .venv`、`.venv\Scripts\Activate.ps1`、`python -m pip install -e ".[gui,dev]"`。単体画像を変換する例は`pixel-tile compile input.png --output output/input --palette 16`です。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "OpenSeeFace"
genre: "3d-motion"
url: "https://github.com/emilianavt/OpenSeeFace"
repo: "emilianavt/OpenSeeFace"
license: "BSD-2-Clause"
stars: 2138
language: "C#"
created: "2020-01-01"
updated: "2026-09-18"
forks: 213
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 222308
archived: false
flags: ["unverified"]
risk_notes: "READMEの追跡品質に関する比較・評価は作者の記述で、独立検証ではありません。Linuxでのonnxruntime修正例もユーザー報告として掲載されています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137294449017286801"]
fetched_at: "2026-12-27T23:44:09.457083+00:00"
---

# OpenSeeFace

## 出来ること

- MobileNetV3ベースの顔ランドマーク検出を行い、ウェブカメラまたは動画ファイルを追跡してデータをUDP送信する。UnityのOpenSeeコンポーネントで受信でき、OpenSeeShowPointsでランドマークを可視化できる。表情検出用のOpenSeeExpressionは利用者ごとの校正に対応する。

## 目的・背景

- READMEでは、アバターアニメーションに使いやすいランドマークを得るためのトラッキングライブラリと説明されている。単体のアバター操作プログラムではない。

## 依存関係

- スクリプト実行ではPython 3.7とonnxruntimeを使用。READMEは依存関係の管理と互換Pythonの利用にuvを推奨し、`uv sync --locked`を案内している。Windows向け配布バイナリではPythonのインストールなしで実行できると記載。

## 実行条件

- コマンドラインから`facetracker.py`を起動し、`--help`で設定可能なオプションを確認する。WindowsではリリースのBinaryフォルダ内の`facetracker.exe`または`run.bat`も利用可能。Unity受信にはOpenSeeコンポーネントを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを使う場合は`uv sync --locked`で環境を用意し、`uv run facetracker.py --help`で引数を確認する。動画でのUnity連携デモは、UnityシーンにOpenSeeとOpenSeeShowPointsを追加して再生し、`uv run facetracker.py --visualize 3 --pnp-points 1 --max-threads 4 -c video.mp4`を実行する。表情検出は対象の表情を保って録画し、頭を動かすデータも集め、必要に応じて会話中のデータを追加してからtrainを有効にする。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "OpenTimelineIO"
genre: "3d-motion"
url: "https://github.com/AcademySoftwareFoundation/OpenTimelineIO"
repo: "AcademySoftwareFoundation/OpenTimelineIO"
license: "Apache-2.0"
stars: 2177
language: "C++"
created: "2016-08-23"
updated: "2026-12-18"
forks: 386
open_issues: 204
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 40
size_kb: 25468
archived: false
flags: ["unverified"]
risk_notes: "READMEはOpenTimelineIOをメディアのコンテナ形式ではないと説明しています。v0.16以降、標準PyPIパッケージにはコアライブラリと一部形式のみが含まれ、追加アダプターには対応するOpenTimelineIO-Pluginsが必要です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Y0urDumble/status/2134381434077098235"]
fetched_at: "2026-12-21T17:29:03.706596+00:00"
---

# OpenTimelineIO

## 出来ること

- 映像編集のカット順・長さと外部メディアへの参照を表す交換形式およびAPIを提供します。タイムラインデータの解釈、操作、シリアライズを行えます。メディア自体を格納する形式ではありません。Pythonバインディングには、レガシー形式を読み書きするアダプタープラグインなどの仕組みがあります。

## 目的・背景

- 異なるファイル形式やアプリケーションとの相互運用を支援するため、コミュニティ製のPythonアダプタープラグインが用意されています。v0.16以降のPyPI標準パッケージはコアライブラリとファイル形式を含み、追加のアダプターが必要な場合は対応するOpenTimelineIO-Pluginsパッケージを使います。

## 依存関係

- Pythonバインディングの導入にはpipを使います。README記載の追加依存として、ビューアー向けのPySide2は `python -m pip install .[view]` で導入できます。

## 実行条件

- READMEではPython 3.9〜3.15およびVFX Reference Platform 2023〜2027のサポートを掲げています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonバインディングを `python -m pip install opentimelineio` で導入します。Python例では `import opentimelineio as otio` の後、`otio.adapters.read_from_file("foo.aaf")` でファイルを読み込み、`timeline.find_clips()` を走査して各クリップの名前と長さを表示します。

## 変更履歴

- 2026-12-22: 初回登録

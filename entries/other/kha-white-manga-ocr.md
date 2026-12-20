---
name: "Manga OCR"
genre: "other"
url: "https://github.com/kha-white/manga-ocr"
repo: "kha-white/manga-ocr"
license: "Apache-2.0"
stars: 2858
language: "Python"
created: "2022-01-15"
updated: "2026-07-19"
forks: 146
open_issues: 43
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1109
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:28:03.491161+00:00"
---

# Manga OCR

## 出来ること

- 日本語テキストを画像から認識するOCR。マンガに多い縦書き・横書き、ルビ、画像に重ねられた文字、さまざまなフォントや低品質画像への対応を目的としている。複数行を一度に処理できる。READMEでは、日本語の一般的な印刷文字にも利用できる一方、手書き文字には対応できない可能性があると説明している。

## 目的・背景

- 日本語マンガに特有の状況でも高品質な文字認識を行うことを主な目的として開発された。

## 依存関係

- TransformersのVision Encoder Decoderフレームワークを使った独自のエンドツーエンドモデル。GPUで実行する場合はPyTorchをREADMEの案内に従って別途導入する。初回実行時に約400 MBのモデルをダウンロードする。

## 実行条件

- Python 3.9以降。新しいPython版はPyTorch依存関係の対応が遅れることがあるため、対応版をPyTorchの案内で確認するようREADMEに記載がある。Linuxのクリップボード監視にはWaylandでwl-copy、X11でxclipが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語の印刷文字をOCR対象として明記。マンガを主対象とする。（出典: https://github.com/kha-white/manga-ocr）

## 最短手順

- pipで `pip install manga-ocr` を実行して導入する。Python APIでは `from manga_ocr import MangaOcr`、`mocr = MangaOcr()` とし、`mocr('/path/to/img')` またはPILで開いた画像を渡して認識する。コマンドラインでクリップボードを監視する場合は `manga_ocr`、画像フォルダーを監視する場合は `manga_ocr "/path/to/sharex/screenshot/folder"` を実行する。初回はモデルのダウンロードがあり、ログに `OCR ready` と表示されてから利用可能。

## 変更履歴

- 2026-12-20: 初回登録

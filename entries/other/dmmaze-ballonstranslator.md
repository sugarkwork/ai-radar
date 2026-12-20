---
name: "BallonsTranslator"
genre: "other"
url: "https://github.com/dmMaze/BallonsTranslator"
repo: "dmMaze/BallonsTranslator"
license: "GPL-3.0"
stars: 5399
language: "Python"
created: "2022-04-09"
updated: "2026-12-18"
forks: 375
open_issues: 258
commits_30d: 40
commit_cadence: "daily"
commits_90d: 100
size_kb: 67632
archived: false
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:27:51.711902+00:00"
---

# BallonsTranslator

## 出来ること

- 公式READMEによると、漫画の一括機械翻訳、画像のマスク編集と修復ブラシ、リッチテキスト編集に対応する。テキスト検出・OCR・消去・翻訳の各モジュールを組み合わせて翻訳し、翻訳文を原文のレイアウト推定に合わせて配置する。LLM翻訳では翻訳履歴や用語集、対応モデルでの画像コンテキスト、要約・記憶を利用できる。READMEは、公開する機械翻訳結果に経験のある翻訳者による校正がない場合、機械翻訳であることを明記するよう求めている。

## 目的・背景

- 漫画翻訳と、翻訳後の画像・テキスト編集を支援するツール。READMEは日漫・美漫と縦スクロール漫画への対応を記載している。

## 依存関係

- READMEによると、プロジェクトはmanga-image-translatorに強く依存する。選択するモジュールによって追加ライブラリが必要になる場合があり、起動時に不足する任意依存関係のインストールを案内する。

## 実行条件

- README記載の導入方法は、WindowsではPowerShellによる自動セットアップ、またはGitHub ReleasesのWindows圧縮パッケージを展開してlaunch_win.batを実行する方法。macOS/Linuxではinstall.shを実行し、導入後はlaunch.shで再起動できる。Windows 7はこれらの方法では非対応で、READMEはPython 3.8を自分で導入してソースから実行する方法を案内している。

対応言語: OCRはREADME記載のモデルによって対応範囲が異なる。manga-image-translator由来のモデルは日・英・中、manga_ocrとPaddleOCRVLMangaは日本語、Hayai OCR v2.7 Supernovaは日本語・中国語・韓国語・英語のテキストブロック認識に対応すると記載。翻訳方向の例として英語から中国語、日本語から英語を挙げる。（出典: https://github.com/dmMaze/BallonsTranslator）
日本語対応: 日本語OCRは、README記載のmanga_ocr、PaddleOCRVLManga、Hayai OCR v2.7 Supernovaで対応。翻訳元言語としての日本語対応範囲は、READMEに包括的な一覧の記載がない。（出典: https://github.com/dmMaze/BallonsTranslator）

## 最短手順

- WindowsではREADME記載のPowerShellコマンドでインストーラーを実行するか、ReleasesからBallonstranslator_win_minium.zipを取得し、展開後にlaunch_win.batを起動する。macOS/Linuxではinstall.shを取得して実行する。起動後、原文と翻訳先の言語を設定し、画像の入ったフォルダーを開いてRunを押す。

## 変更履歴

- 2026-12-20: 初回登録

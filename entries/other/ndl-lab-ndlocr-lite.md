---
name: "NDLOCR-Lite"
genre: "other"
url: "https://github.com/ndl-lab/ndlocr-lite"
repo: "ndl-lab/ndlocr-lite"
license: "CC-BY-4.0"
stars: 1506
language: "Python"
created: "2026-02-13"
updated: "2026-12-02"
forks: 101
open_issues: 9
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 31
size_kb: 369159
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/sakai_seven/status/2131221246302199933"]
fetched_at: "2026-12-27T21:40:01.782752+00:00"
---

# NDLOCR-Lite

## 出来ること

- 図書・雑誌などの資料画像をOCR処理し、テキストデータを作成する。レイアウト認識、文字列認識、読み順整序を組み合わせる。READMEには日本語活字・手書き文字の評価結果とOCR出力例が掲載されている。

## 目的・背景

- NDLOCRの軽量版を目指して開発されたOCR。一般的な家庭用コンピュータで資料画像をテキスト化できるよう、GPUを必要としない処理を特徴としている（READMEの説明）。

## 依存関係

- コマンドライン利用にはPython 3.11以上が必要。モデル構成はレイアウト認識にDEIMv2、文字列認識にPARSeq、表構造認識にTableCenterNetを使用するとREADMEに記載。配布アプリの実行時ライブラリ等の条件は同梱ライセンス資料を参照。

## 実行条件

- Windows 11、macOS Sequoia（Apple M4）、Ubuntu 22.04で動作確認したとREADMEに記載。デスクトップ版は日本語（全角文字）を含まないパスへの配置を推奨。pip/uv版は初回実行時にモデルを取得するため、ネット接続と約157 MBの空き容量が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語の資料画像を入力するOCRとして、日本語活字の評価および手書き文字評価がREADMEに記載されている。（出典: https://github.com/ndl-lab/ndlocr-lite）

## 最短手順

- Python 3.11以上の環境で `pip install ndlocr-lite` を実行し、画像1枚なら `python3 ocr.py --sourceimg 画像ファイル --output 出力先`、ディレクトリ内の画像をまとめて処理するなら `python3 ocr.py --sourcedir 入力ディレクトリ --output 出力先` を実行する。pip/uv配布物はONNXモデルを含まず、初回OCR時にモデルを取得してSHA-256を検証し、ユーザーキャッシュに保存する（README記載、未検証）。

## 変更履歴

- 2026-12-27: 初回登録

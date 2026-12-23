---
name: "EasyOCR"
genre: "other"
url: "https://github.com/JaidedAI/EasyOCR"
repo: "JaidedAI/EasyOCR"
stars: 30241
forks: 3636
open_issues: 554
size_kb: 161637
language: "Python"
created: "2020-03-14"
updated: "2026-11-13"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134044282961231970"]
fetched_at: "2026-12-23T12:49:50.517973+00:00"
---

# EasyOCR

## 出来ること

- 画像から文字を認識し、文字領域の座標・認識文字列・信頼度を取得する。detail=0では文字列のみを返す。画像パス、OpenCVのNumPy配列、画像ファイルのバイト列、画像の直接URLを入力できる。

## 目的・背景

- 画像内の文字をプログラムから取得するためのOCRライブラリ。READMEでは検出にCRAFT、認識にCRNNを使用すると説明している。

## 依存関係

- 深層学習の実行にはPyTorchを使用。Windowsではtorchとtorchvisionを先に導入するよう案内されている。オプションのDBNet検出器では初回使用時にC++/CUDA演算をコンパイルするためNinjaが必要。

## 実行条件

- CPUのみで実行する場合はReaderにgpu=Falseを指定する。WindowsでCPUのみを使う場合、PyTorchの導入時にCUDA=Noneを選択する。モデル重みは自動取得されるほか、手動配置も可能。

対応言語: READMEは80以上の対応言語を案内。中国語簡体字と英語の組み合わせを使用例に掲載。言語の組み合わせには制約がある。（出典: https://github.com/JaidedAI/EasyOCR）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. pip install easyocr を実行する。Windowsでは先にPyTorch公式手順でtorchとtorchvisionを導入する。
2. Pythonで import easyocr を実行する。
3. reader = easyocr.Reader(['ch_sim','en'], gpu=False) でモデルを読み込む。
4. result = reader.readtext('chinese.jpg') で画像を認識する。
5. 文字列だけ必要なら reader.readtext('chinese.jpg', detail=0) を使う。
CLI例は easyocr -l ch_sim en -f chinese.jpg --detail=1 --gpu=True。

## 変更履歴

- 2026-12-23: 初回登録

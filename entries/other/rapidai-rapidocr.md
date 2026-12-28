---
name: "RapidOCR"
genre: "other"
url: "https://github.com/RapidAI/RapidOCR"
repo: "RapidAI/RapidOCR"
flags: ["unverified"]
risk_notes: "投稿の「日本語の精度」や、MarkItDownと組み合わせてPDF・Excel内の表やスクリーンショットを漏れなくMarkdown化できるという説明は、添付READMEでは確認できない。日本語の対応範囲もREADMEの記載だけでは不明。"
stars: 8941
forks: 816
open_issues: 49
size_kb: 22355
language: "Python"
created: "2021-01-04"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 30
commits_90d: 52
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/okapi_fukugyo/status/2137219271197667779"]
fetched_at: "2026-12-28T12:14:58.840941+00:00"
---

# RapidOCR

## 出来ること

- 画像内の文字を認識するOCRツール。READMEは中国語・英語を標準で認識すると説明し、他の対応言語はModel Listを参照するよう案内している。

## 目的・背景

- READMEによると、PaddleOCRのモデルをONNX形式へ変換し、複数の端末やプログラミング言語でOCRをデプロイしやすくすることを目指すプロジェクト。

## 依存関係

- READMEの基本導入例は `pip install rapidocr onnxruntime`。

## 実行条件

- READMEのバッジにはPython 3.8以上、Linux・Windows・Mac対応とある。

対応言語: READMEで標準対応として明記されている認識言語は中国語と英語。他の対応言語はModel List参照とされ、添付READMEだけでは一覧を確定できない。（出典: https://github.com/RapidAI/RapidOCR）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install rapidocr onnxruntime` を実行。
2. Pythonで `from rapidocr import RapidOCR`、`engine = RapidOCR()` として認識器を作る。
3. `result = engine(img_url)` のように画像URLを渡して認識し、`print(result)` で結果を表示する。必要に応じて `result.vis("vis_result.jpg")` で可視化結果を保存する。

## 変更履歴

- 2026-12-28: 初回登録

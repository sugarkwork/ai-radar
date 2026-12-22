---
name: "FineRich-27B"
genre: "model-serving"
url: "https://huggingface.co/inclusionAI/finerich_27B"
model: "inclusionAI/finerich_27B"
license: "不明"
flags: ["unverified"]
risk_notes: "27B固有の推論依存関係、配備条件、重みのライセンスはモデルカードを直接取得できず未確認。GitHubのApache-2.0表記はコードに関するもの。性能は作者の報告。"
downloads: 390
likes: 2
created: "2026-12-17"
updated: "2026-12-21"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135259798673223915"]
fetched_at: "2026-12-22T12:59:32Z"
---

# FineRich-27B

## 出来ること

- FineRichは文書、図表、スライド、ウェブページなどの文字を含む画像を対象とする視覚言語モデル系列。論文は細かな文字の認識と回答の根拠領域を扱う手法を説明している。性能の評価条件は論文とFRBenchを参照。

## 目的・背景

- 画像内の小さな文字や局所的な情報を読み取ることを目的とする。作者はHTMLによる合成データ生成、領域から画像への自己蒸留、複数タスクのGRPO学習を報告している。https://arxiv.org/html/2612.11339v1

## 収録ファイル

- 対象はHugging Faceの27Bモデル。関連する公式GitHubにはFRBench評価用のeval.py、parsing_eval_utils、requirements.txtがある。評価コードはモデル重みとは別。

## 実行条件

- 公式GitHubの評価手順はConda、Python 3.11、requirements.txtの依存関係を指定。LaTeX形式の表を評価する場合はlatexmlが必要。27B推論環境の条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- FRBench評価では公式GitHub READMEに従い環境を作成し、同じ正解データ版のIDをキー、元のモデル応答を値とするJSONを用意する。python eval.py --prediction predictions.json --gt data/test.parquet --save_dir evaluation_metric を実行するとmetrics.jsonに集計結果を保存する。領域指定は0～1000に正規化した座標の <box>x0, y0, x1, y1</box> を使用する。https://github.com/inclusionAI/FineRich

## 変更履歴

- 2026-12-22: 初回登録

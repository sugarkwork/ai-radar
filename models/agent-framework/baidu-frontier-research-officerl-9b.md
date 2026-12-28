---
name: "OfficeRL-9B"
genre: "agent-framework"
url: "https://huggingface.co/baidu-frontier-research/OfficeRL-9B"
model: "baidu-frontier-research/OfficeRL-9B"
license: "apache-2.0"
downloads: 140
likes: 1
created: "2026-12-07"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "モデルカード記載の評価値は配布者によるDocker sandbox内の報告で、独立した実測ではありません。Apache-2.0の公開表記にはベースモデルQwen/Qwen3.5-9Bの利用条件が適用されると記載されています。ベースモデル側の具体的な条件はここでは確認していません。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2130668287902036464"]
fetched_at: "2026-12-28T12:16:04.380699+00:00"
---

# OfficeRL-9B

## 出来ること

- 配布元は、Excel・Word・PowerPointの編集を行うマルチモーダルなOffice編集エージェントとして説明しています。モデルカード掲載の評価では、OfficeRL-9BについてSpreadsheetBench Verif. 60.8%、PPT-Eval成功率52.5%・平均70.3、WordEval 19.8%、OmegaUse-OfficeVal comp. 7.4%・dim1 80.0%、OfficeRL-Val-96 score 60.7・SR 35.4%を報告しています。

## 目的・背景

- Qwen/Qwen3.5-9Bをベースに、OfficeRL-500のExcel・Word・PowerPoint向け合成タスクで、DPPO-TVと決定的なOOXML報酬を用いてファインチューニングしたモデルです。公式リポジトリは、Office編集エージェントの学習用環境、検証可能なタスク合成、評価用の仕組みを公開しています。

## 収録ファイル

- Hugging FaceのモデルリポジトリにSafetensors形式の重みが公開されています。モデルサイズは9Bパラメータ、テンソル型はBF16と記載されています。

## 実行条件

- モデルカード記載の利用例は、vLLMでモデルをserveし、--enable-auto-tool-choice と --tool-call-parser qwen3_coder を指定する方法です。評価はOfficeRLのDocker sandboxでtemperature=1.0、top_p=1.0として実施したと配布者が記載しています。

対応言語: Hugging Faceのモデルカード表示タグは英語・中国語。言語別の評価条件や日本語対応の明示は確認できず、日本語対応は不明。（出典: https://huggingface.co/baidu-frontier-research/OfficeRL-9B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例：

```bash
vllm serve baidu-frontier-research/OfficeRL-9B \
  --enable-auto-tool-choice \
  --tool-call-parser qwen3_coder
```

学習の詳細、Docker sandbox、評価スクリプトは公式リポジトリを参照してください。

## 変更履歴

- 2026-12-28: 初回登録

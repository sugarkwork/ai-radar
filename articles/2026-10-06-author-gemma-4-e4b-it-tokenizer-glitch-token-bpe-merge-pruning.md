---
name: "Gemma 4 E4B-it tokenizer の glitch token を BPE merge pruning で修正する提案"
genre: "article"
url: "https://huggingface.co/google/gemma-4-E4B-it/discussions/50"
published: "2026-10-06"
flags: ["unverified"]
risk_notes: "219個のglitch tokenの特定根拠、通常テキストのベンチマーク、出力例、回帰評価はPR投稿者の記述。独立した再現・実用効果は確認していないため、効果と再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2123024942920818999"]
fetched_at: "2026-12-24T04:05:51.903826+00:00"
---

# Gemma 4 E4B-it tokenizer の glitch token を BPE merge pruning で修正する提案

## テーマ

- Gemma 4 E4B-it の tokenizer.json に対する、glitch token 修正の提案。

## 著者の主張

- 投稿者は、embedding vector analysisで特定した219個のglitch tokenについて、該当するBPE mergeを削除する方法を説明している。語彙項目とtoken ID、モデル重みは変更せず、対象文字列が構成サブワードに分割されるようにするという。例として `drawingCodehint` を単一tokenから `drawingCode` と `hint` に分けるケースを示し、tokenizerの語彙数は262,144のまま、253個のmergeを除去したと記載している。これらの評価・効果は投稿者の報告。

## 裏取り・注意点

- PRページの公開表示は2026-10-06。Gemma 4 E4B-itのコミット履歴では、#50の修正が2026-11-03にmainへ取り込まれたことを確認できる。PR本文にあるembedding分析、ベンチマーク、出力例、回帰評価は独立に検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Hugging Face PR #50](https://huggingface.co/google/gemma-4-E4B-it/discussions/50) ／ [Gemma 4 E4B-it commit history](https://huggingface.co/google/gemma-4-E4B-it/commits/main)

## 変更履歴

- 2026-12-24: 初回登録

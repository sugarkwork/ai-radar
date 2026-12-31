---
name: "Gemma 4 26B A4B-it QAT GGUF (UD-Q4_K_XL)"
genre: "other"
url: "https://huggingface.co/unsloth/gemma-4-26B-A4B-it-qat-GGUF"
model: "unsloth/gemma-4-26B-A4B-it-qat-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿のRX 9070 XT・32K設定・平均305.6 tok/sという数値は対象モデルの公式資料では確認できず、投稿者の実測報告として扱う。公式ページは14.2 GBのUD-Q4_K_XL重みと252 MBのMTPファイルを示すが、16GB GPUでの32K実行適合性は明記していない。"
downloads: 391488
likes: 542
created: "2026-06-05"
updated: "2026-07-17"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/ren_ai_coach/status/2138438306761253052"]
fetched_at: "2026-12-31T21:01:48Z"
---

# Gemma 4 26B A4B-it QAT GGUF (UD-Q4_K_XL)

## 出来ること

- 26B A4BのMoEモデル。公式モデルカードはテキスト・画像入力とテキスト出力、文章生成、コーディング、推論などを説明している。llama.cpp向けUD-Q4_K_XL GGUFが配布され、MTPドラフターを使う推測デコード手順も掲載されている。

## 目的・背景

- GoogleのGemma 4を量子化認識学習（QAT）したGGUF配布物。公式モデルカードでは、QATによりメモリ要件を下げつつbfloat16に近い品質を保つことを目指すと説明している。この品質に関する記載は配布者の説明であり、ここでは独立評価として扱わない。

## 収録ファイル

- 対象ページのファイル一覧にはUD-Q4_K_XL GGUF（14.2 GB）、BF16のmmproj（1.19 GB）、MTPドラフター（252 MB）が掲載されている。公式READMEには他のMTP精度も案内されている。

## 実行条件

- 公式READMEにはllama.cppでの利用例があり、MTP利用時は`--spec-type draft-mtp --spec-draft-n-max 4`を指定する例がある。MTP READMEは2026-06-07以降にMTPがllama.cppへ統合されたため、それ以降のビルドが必要と説明している。VRAM容量別の適合条件や32Kコンテキストでの必要メモリは公式ページに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、llama.cppを導入して`llama serve -hf unsloth/gemma-4-26B-A4B-it-qat-GGUF:UD-Q4_K_XL`または`llama cli -hf unsloth/gemma-4-26B-A4B-it-qat-GGUF:UD-Q4_K_XL`を実行する。MTPを使う場合の例は`llama-server -hf unsloth/gemma-4-26B-A4B-it-qat-GGUF:UD-Q4_K_XL --spec-type draft-mtp --spec-draft-n-max 4 -ngl 999 -fa on`。GPUや長いコンテキストでの実行可否は環境に依存する。

## 変更履歴

- 2026-12-31: 初回登録

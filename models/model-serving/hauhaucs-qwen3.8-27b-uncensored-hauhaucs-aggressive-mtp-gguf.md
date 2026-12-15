---
name: "Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF"
genre: "model-serving"
url: "https://huggingface.co/HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF"
model: "HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF"
license: "apache-2.0"
downloads: 1292702
likes: 2489
created: "2026-08-17"
updated: "2026-08-17"
flags: ["unverified"]
risk_notes: "16GB/24GB GPU向けの推奨量子化が実際に動作するかは、カードのファイル容量だけでは確認できない。配布者の「0/465 Refusals」と速度比較は配布者による報告で、独立した再現確認はない。APIの言語タグは英語・中国語・多言語を示すが、対応言語の具体的範囲と日本語対応は一次資料から確定できない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/mingzi206/status/2120436807158649016"]
fetched_at: "2026-12-15T08:07:05Z"
---

# Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF

## 出来ること

- 配布元カードは、本モデルを画像・動画入力に対応するDense 27Bモデルと説明している。画像・動画入力には別ファイルのvision projectorが必要。カードはAggressive版について、直接回答し拒否動作をしないことを意図した版と説明し、「0/465 Refusals」と記載している。これは配布者の説明・報告であり、独立評価ではない。FastMTPの速度向上も配布者が特定条件の比較として報告している。

## 目的・背景

- 配布者は、Qwen3.8-27Bの能力を保ちながらAggressive uncensoring profileを適用したリリースと説明している。拒否率や能力の独立した検証結果は確認していない。

## 収録ファイル

- カードには複数のGGUF量子化ファイルが掲載されている。例としてIQ4_XSは15.71 GB、Q4_K_Pは17.92 GB、Q5_K_Pは20.22 GB。vision projectorは別ファイルで、FastMTP用sidecarも掲載されている。projectorは画像・動画入力時に必要とカードに記載されている。

## 実行条件

- カードにはllama.cpp、Ollama、vLLMなどの利用例がある。FastMTPを使う手順では、カード指定のllama.cppコミット、カード掲載patch、ビルド環境、FastMTP sidecarが必要とされる。量子化ファイルの容量だけでは必要VRAMや実行可否は確定できず、投稿にあるGPUメモリ別の推奨動作は確認できていない。

対応言語: Hugging Face APIの言語タグは英語(en)、中国語(zh)、multilingual。具体的な対応言語一覧や各言語の条件は確認できない。（出典: https://huggingface.co/api/models/HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード掲載の例：`ollama run hf.co/HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF:IQ2_M`。llama.cppでは `llama serve -hf HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF:IQ2_M` または `llama cli -hf HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF:IQ2_M`。この精査ではコマンドを実行していない。

## 変更履歴

- 2026-12-15: 初回登録

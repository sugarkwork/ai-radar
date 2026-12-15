---
name: "GLM-5.3-Flash hand-mixed GGUF（AJ-IQ2_XXS／AJ-IQ3_XXS）"
genre: "model-serving"
url: "https://huggingface.co/aj9o9/GLM-5.3-Flash-GGUF"
model: "aj9o9/GLM-5.3-Flash-GGUF"
license: "mit"
downloads: 6436
likes: 26
created: "2026-08-26"
updated: "2026-09-01"
flags: ["unverified"]
risk_notes: "README記載の速度・品質評価は配布者による測定・主張で、独立検証は未確認。AJ-IQ3_XXSは配布者もベンチマーク未実施としている。READMEの言語メタデータは英語・中国語だが、日本語対応の有無は記載から確認できない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ren_ai_coach/status/2127581620395811261"]
fetched_at: "2026-12-15T08:01:00.388817+00:00"
---

# GLM-5.3-Flash hand-mixed GGUF（AJ-IQ2_XXS／AJ-IQ3_XXS）

## 出来ること

- 配布者は、GLM-5.3-Flashを手動でテンソル別に量子化したGGUFとして、AJ-IQ2_XXS（87.35 GB、2.23 bpw）とAJ-IQ3_XXS（112.40 GB、2.80 bpw）を掲載しています。READMEでは、テキスト生成モデルとしての実行例とllama.cpp等からの利用方法を案内しています。

## 目的・背景

- 配布者は、モデルの大部分を占めるルーティング専門家の量子化と、注意機構等のテンソルを比較的高い精度で保持する配分を説明しています。README記載では、IQ2版は24 GB GPUと64 GBシステムRAM、IQ3版は128 GBユニファイドメモリ、または小規模なオフロードを伴う96 GB GPUが実行目安です。これらは配布者の説明であり、個別環境での動作を保証するものではありません。

## 収録ファイル

- READMEのファイル一覧では、AJ-IQ2_XXSは2分割、AJ-IQ3_XXSは3分割のGGUFです。IQ2版の起動例は第1 shardを指定し、llama.cppが残りのshardを検出する形式です。

## 実行条件

- 配布者のREADMEによると、実行にはllama.cppの未マージPR #27752にある修正、または同等のコミット以降が必要です。古いコミットではCPU専門家経路でNaNが返ると記載されています。OS別インストール例はmacOS・LinuxとWindowsにありますが、必要なメモリは量子化・GPUオフロード設定で異なります。

対応言語: モデルカードのlanguageメタデータは英語（en）と中国語（zh）。これは対応言語の完全な範囲や日本語対応を明示した記述ではない。（出典: https://huggingface.co/aj9o9/GLM-5.3-Flash-GGUF/blob/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのllama.cpp例：96 GB以上のGPUで全てGPU実行する場合は、`llama-server -m GLM-5.3-Flash-AJ-IQ2_XXS-00001-of-00002.gguf -ngl 99 -fa on -c 131072 -ctk q8_0 -ctv q8_0 --jinja`。24 GB GPUとシステムRAMを使う例は、`llama-server -m GLM-5.3-Flash-AJ-IQ2_XXS-00001-of-00002.gguf -ngl 99 -cmoe -fa on -c 32768 -ctk q8_0 -ctv q8_0 --jinja`。READMEは、GPUに余裕があれば`-cmoe`より`-ncmoe N`でGPU上に保持する層数を指定する方法も案内しています。これらは配布元記載の手順で、ここでは実行確認していません。

## 変更履歴

- 2026-12-15: 初回登録

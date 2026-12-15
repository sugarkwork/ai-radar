---
name: "NVIDIA Nemotron-3.5-Bolt-E4B-4GB"
genre: "model-serving"
url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB"
model: "nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB"
license: "other"
flags: ["unverified"]
risk_notes: "8GB VRAMでの実行可否は一次資料から確認できず、特定環境での実用性・再現性も未確認。"
downloads: 245407
likes: 786
created: "2026-10-05"
updated: "2026-12-04"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ren_ai_coach/status/2127208404653601021"]
fetched_at: "2026-12-15T08:14:38Z"
---

# NVIDIA Nemotron-3.5-Bolt-E4B-4GB

## 出来ること

- NVIDIAは、Gemma-4-E4B-itを追加学習した小型言語モデルと説明し、複数ターンのツール利用、指示追従、入力への根拠づけを改善したと記載している。ローカルアシスタントや組み込みインターフェースなどを用途に挙げている。これは開発元の説明であり、独立した性能確認ではない。

## 目的・背景

- 低メモリ使用と短い初回応答時間を重視したモデルとして説明されている。投稿者は8GB VRAMでの運用候補として紹介しているが、実行可否は環境やコンテキスト長に左右され、一次資料から8GBでの動作条件は確認できない。

## 収録ファイル

- 対象リポジトリではGGUF形式のQ4_K_Mモデルを配布しており、モデルカードのファイル表示は6.18 GB。

## 実行条件

- モデルカードはテキスト入出力、最大64Kトークンのコンテキスト長を記載し、llama.cpp、Transformers、vLLM、SGLangなどの利用例を掲載している。ハードウェア別の最低要件や8GB VRAMでの実行可否は確認できない。

対応言語: モデルカードの記載では、英語、スペイン語、フランス語、ドイツ語、イタリア語、日本語などに対応。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB/blob/main/README.md）
日本語対応: 日本語はモデルカードに対応言語の一つとして記載されている。日本語での品質は独立確認していない。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB/blob/main/README.md）

## 使い方

- 公式モデルカードには、llama.cppで `llama serve -hf nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB:Q4_K_M` を実行してサーバーを起動する例がある。Transformersなどの例も掲載されている。これらはカード掲載の手順であり、この審査では実機実行していない。

## 変更履歴

- 2026-12-15: 初回登録

---
name: "Nemotron-Labs-Sigma-3B-instruct"
genre: "other"
url: "https://huggingface.co/nvidia/Nemotron-Labs-Sigma-3B-instruct"
model: "nvidia/Nemotron-Labs-Sigma-3B-instruct"
license: "other"
downloads: 3137
likes: 9
created: "2026-10-05"
updated: "2026-12-06"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122497959438737832"]
fetched_at: "2026-12-22T12:25:46Z"
---

# Nemotron-Labs-Sigma-3B-instruct

## 出来ること

- NVIDIAのモデルカードによると、指示追従向けの3B連続拡散言語モデル。チャット、質問応答、推論、コード生成を用途として挙げ、テキストをブロック単位で並列生成する。

## 目的・背景

- Sigma-3B Baseを教師ありファインチューニングしたInstruct版。NVIDIAは拡散による並列デコードと少ないdenoising stepでの生成研究・利用を想定用途として記載している。速度や品質に関する記述はモデル提供者の説明であり、独立した実測ではない。

## 収録ファイル

- Hugging Faceの対象リポジトリにモデルカード、chat_template.jinja、設定・推論用Pythonファイル、重みファイル等が掲載されている。

## 実行条件

- モデルカード記載の条件はPyTorch 2.4以上、Transformers 4.55以上、trust_remote_codeを使ったリポジトリの推論コード読み込み。LinuxおよびNVIDIA Ampere、Blackwell、Hopper、Lovelaceが記載され、CUDA対応NVIDIA GPU上でbfloat16を使用する。CPU推論は非対応。入力は英語、プロンプトと生成分を合わせて最大8,192トークン。ライセンスはNVIDIA Nemotron Open Model License。

対応言語: モデルカードで明示される対応言語は英語。（出典: https://huggingface.co/nvidia/Nemotron-Labs-Sigma-3B-instruct）
日本語対応: モデルカードが明示する対応言語は英語のみ。日本語対応は資料上確認できず、不明。（出典: https://huggingface.co/nvidia/Nemotron-Labs-Sigma-3B-instruct）

## 使い方

- 会話はリポジトリ同梱のchat_template.jinjaで整形する。モデルカードはTransformers経由でtrust_remote_codeを有効にしてロードし、CUDA対応NVIDIA GPUへ移してbfloat16で推論する手順を案内している。コード補完ベンチマークでは、会話テンプレートを付けず生のプロンプトを渡すよう記載。

## 変更履歴

- 2026-12-22: 初回登録

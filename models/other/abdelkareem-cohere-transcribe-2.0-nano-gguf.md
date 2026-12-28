---
name: "Cohere Transcribe 2.0 Nano — Outlier-Aware & Asymmetric GGUFs"
genre: "other"
url: "https://huggingface.co/Abdelkareem/cohere-transcribe-2.0-nano-gguf"
model: "Abdelkareem/cohere-transcribe-2.0-nano-gguf"
license: "apache-2.0"
downloads: 842
likes: 0
created: "2026-12-08"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "速度・精度の数値は配布者が特定環境・10.02秒のテスト音声で報告した値で、独立検証は未確認。Hex 3.7.0では記載のテンソル形式を読み込めないと配布者が説明している。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130605135139065974"]
fetched_at: "2026-12-28T16:23:40Z"
---

# Cohere Transcribe 2.0 Nano — Outlier-Aware & Asymmetric GGUFs

## 出来ること

- Cohere Transcribe 2.0 Nanoを基にした、transcribe.cpp向けの混合精度GGUF。配布ページには、エンコーダーをBF16に保ちデコーダーをQ4_K_Mにした830 MB版と、指定された外れ値テンソルをBF16にした367 MB版の2ファイルが掲載されている。配布者は両版の速度とgreedy transcript parityを測定した結果を掲載している。

## 目的・背景

- 配布者は、エンコーダー内の活性化スケールの大きな外れ値と、エンコーダー・デコーダーの計算特性に合わせて精度形式を非対称にした理由を説明している。Hex 3.7.0はBF16およびQ4_Kテンソルを拒否すると配布者が記載し、この2ファイルをtranscribe.cppで使うよう案内している。

## 収録ファイル

- BF16エンコーダー＋Q4_K_Mデコーダー版（830 MB）と、指定された14個のエンコーダーテンソルをBF16、それ以外をQ4_K_MにしたOutlierSafe版（367 MB）。

## 実行条件

- 配布ページの記載ではtranscribe.cpp v0.6.0以降が必要。CUDA GPUまたはCPU向けの例が掲載されている。CPU例は16スレッドを指定し、tasksetでCPUコアを指定している。配布者はHex 3.7.0のMetal/Vulkan取込でBF16およびQ4_Kが拒否されると記載している。

対応言語: 配布ページは14言語対応と表示しているが、確認したページ上では言語名の一覧を確認できない。（出典: https://huggingface.co/Abdelkareem/cohere-transcribe-2.0-nano-gguf）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- transcribe.cppのtranscribe-cliでGGUFファイルを指定し、言語と音声ファイルを渡す。配布ページのGPU例は `transcribe-cli -m cohere-transcribe-2.0-nano-BF16enc-Q4Kdec.gguf -l ar audio.wav`。CPU例は `taskset -c 0-15 transcribe-cli --threads 16 -m cohere-transcribe-2.0-nano-OutlierSafe-Q4_K_M.gguf -l ar audio.wav`。

## 変更履歴

- 2026-12-28: 初回登録

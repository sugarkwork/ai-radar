---
name: "Muse Glimmer 1.5 (30B) with llamAmpere on Dual RTX 3060 12GB (448K Context + Vision)"
genre: "article"
url: "https://udero.io/blog/muse-glimmer-15-30b-with-llamaampere-beats-vllm-and-llamacpp-on-dual-rtx-3060-12gb-448k-context-vision"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "速度・VRAM等の数値は記事著者による特定環境での報告で、独立実測ではなく、他環境での再現性は未確認。投稿に添えられたBasalt-Ampere READMEは記事内のllamAmpereとは別プロジェクトであり、READMEの対応モデル・OS・依存条件・ライセンスを記事へ適用できない。記事に使われたllamAmpereの公式READMEやライセンスは今回確認できていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ai_hakase_/status/2137889884148818177"]
fetched_at: "2026-12-31T23:34:29.126017+00:00"
---

# Muse Glimmer 1.5 (30B) with llamAmpere on Dual RTX 3060 12GB (448K Context + Vision)

## テーマ

- 2枚のNVIDIA GeForce RTX 3060 12GBでMuse Glimmer 1.5 (30B)をllamAmpere、vLLM、llama.cppで動かした構成と比較。llamAmpere側について、tensor split、DFlash-2、q8_0 KV cache、448Kコンテキスト、画像入力の設定を記載している。

## 著者の主張

- 著者はllamAmpereの設定で、短い入力のprompt processingが588.0–631.8 tok/s、444K時が287.6 tok/s、444K時の生成速度がCode 40.8–44.7 tok/s・Chat 32.0–35.2 tok/sだったと報告。PNG画像入力についても、448Kコンテキストでmmprojの重みをホストRAMに置く設定と処理時間を示している。これらは記事著者の環境・測定方法による報告。記事にはsystemdサービスとモデルpresetの設定例がある。

## 裏取り・注意点

- 記事本文に公開日（2026-12-28）、ハードウェア構成、ソフトウェア版の記載、および具体的な設定・測定方法がある。添付されたBasalt-Ampere READMEは別プロジェクトで、NVIDIA Ampere/Ada向けのLLM推論エンジン、Linux/Windows x64、CUDA 13等の要件とビルド手順を説明している。記事のllamAmpereのREADMEとしては扱えず、記事の設定・互換性・ライセンスの裏付けにもならない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・設定・著者報告：[Udero記事](https://udero.io/blog/muse-glimmer-15-30b-with-llamaampere-beats-vllm-and-llamacpp-on-dual-rtx-3060-12gb-448k-context-vision)。投稿に添付された別プロジェクトのREADME：[dunkman/Basalt-Ampere](https://github.com/dunkman/Basalt-Ampere)。

## 変更履歴

- 2027-01-01: 初回登録

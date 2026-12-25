---
name: "Qwen2.5-VL-7B-NSFW-Caption-V4-GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/Qwen2.5-VL-7B-NSFW-Caption-V4-GGUF"
model: "mradermacher/Qwen2.5-VL-7B-NSFW-Caption-V4-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿の8GB GPUで動作するという主張は、配布元資料にVRAM実測やコンテキスト長の条件がなく、保証できない。ファイル容量と実行時VRAMは異なる。ComfyUIでの互換性について利用者によるエラー報告があるが、対応構成全般への適用は不明。"
downloads: 4746
likes: 16
created: "2025-09-27"
updated: "2026-12-15"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/JubayarAdnan/status/2136071236472254658"]
fetched_at: "2026-12-25T01:03:54Z"
---

# Qwen2.5-VL-7B-NSFW-Caption-V4-GGUF

## 出来ること

- 画像を入力して文章によるキャプションを生成する用途のGGUFモデル。配布元はQwen2.5-VL-7B-NSFW-Caption-V4の静的量子化版として公開している。成人向け画像を扱う用途を含む。生成内容の正確さや詳細度について独立した評価結果は確認できていない。

## 目的・背景

- 元モデルをローカル推論環境で利用できるよう、複数の量子化形式で配布している。画像入力用の補助ファイルも提供され、用途やメモリ予算に応じて量子化形式を選択できる。

## 収録ファイル

- Q4_K_Mはモデルカード上で約4.8GB、画像用補助ファイルmmproj-Q8_0は約0.8GB。mmproj-f16は約1.5GB。ほかにQ2_K、Q3_K系、IQ4_XS、Q4_K_S、Q5_K系、Q6_K、Q8_0、f16などが掲載されている。容量表記は配布者の概算。

## 実行条件

- 配布ページはllama.cpp、Ollama、Docker Model Runnerなどの実行例を掲載。画像入力には対応するマルチモーダル実装とmmprojが必要。GPUメモリ消費は量子化形式、画像サイズ、コンテキスト長、GPUへの配置に依存するため、8GBでの全構成の動作は確認できない。

対応言語: 配布ページの言語タグはChinese、English。機能別の対応範囲や日本語対応についての明示的な説明は確認できない。（出典: https://huggingface.co/mradermacher/Qwen2.5-VL-7B-NSFW-Caption-V4-GGUF）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページではllama.cppの対応版を使い、llama cli -hf mradermacher/Qwen2.5-VL-7B-NSFW-Caption-V4-GGUF:Q4_K_M または llama serve -hf mradermacher/Qwen2.5-VL-7B-NSFW-Caption-V4-GGUF:Q4_K_M とする例を示している。画像入力時は対応する画像用補助ファイルが読み込まれることを確認する。配布元の実行例は実行していない。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "Huihui DeepSeek V4.1 Flash 1017 Abliterated GGUF"
genre: "model-serving"
url: "https://huggingface.co/huihui-ai/Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF"
model: "huihui-ai/Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF"
license: "mit"
flags: ["unverified"]
risk_notes: "llama.cpp公式リリースb11870の記載から確認できるのはDeepSeek-V4.1-Flashアーキテクチャの追加までで、この配布物およびStrata/Unsloth各パッチを最新llama.cppで動作確認した記録は確認できない。配布者はStrata patchについて対象となるCoder版IQ2_XXSにユーザー自身で適用するよう記載している。モデルの実用性・再現性は未確認。"
downloads: 253810
likes: 342
created: "2026-10-25"
updated: "2026-11-08"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/support_huihui/status/2115853356933796183"]
fetched_at: "2026-12-15T08:20:46.594390+00:00"
---

# Huihui DeepSeek V4.1 Flash 1017 Abliterated GGUF

## 出来ること

- 配布者は、このモデルをDeepSeek-V4.1-Flash-1017をabliterationした「uncensored」版と説明している。これは配布者による説明であり、出力傾向や安全性を独立評価した結果ではない。GGUFの量子化ファイルを含み、モデルカードにはllama.cppでローカル実行する例がある。

## 目的・背景

- 配布者によると、abliterationはTransformersを使わず、llama.cppのGGUFモデルを用いて実施した。具体的な手法の参照先としてcvector-generatorを案内している。

## 収録ファイル

- モデルカードには複数の量子化版のほか、mmproj-BF16.gguf、Strata関連ファイル、Unsloth関連ファイルやパッチ用ファイルが掲載されている。ファイル一覧・サイズは配布ページを参照。ライセンス表示はMIT。

## 実行条件

- モデルカードにはllama.cppのmacOS/Linux向けインストール例と、Windowsのwinget、ソースビルドの例がある。例ではIQ1_S量子化を指定している。必要なメモリ量や各量子化の実機性能は確認できていない。公式llama.cppのb11870リリースにはDeepSeek-V4.1-Flashアーキテクチャ追加が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例: `llama serve -hf huihui-ai/Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF:IQ1_S` でローカルOpenAI互換サーバーを起動する。または `llama cli -hf huihui-ai/Huihui-DeepSeek-V4.1-Flash-1017-abliterated-GGUF:IQ1_S` で端末から推論する。ページには別の実行環境向け手順もある。動作は独立検証していない。

## 変更履歴

- 2026-12-15: 初回登録

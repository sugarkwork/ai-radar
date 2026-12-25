---
name: "Hy4-flash-GGUF"
genre: "other"
url: "https://huggingface.co/nace-ai/Hy4-flash-GGUF"
model: "nace-ai/Hy4-flash-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "LICENSE本文は取得できず、商用利用条件の詳細は未確認。モデルカードは大規模Model-as-a-Service事業者に関する第10条を案内している。"
downloads: 5651
likes: 10
created: "2026-11-18"
updated: "2026-11-23"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123568057079463952"]
fetched_at: "2026-12-25T07:36:43Z"
---

# Hy4-flash-GGUF

## 出来ること

- Tencent Hy4-flashのGGUF量子化版。テキスト生成に利用する。配布元は量子化方式ごとのサイズと評価結果を掲載している。IQ3_XXSのLiveCodeBenchは配布元の報告で39/100。

## 目的・背景

- Nace.AIによる量子化配布。配布元によると、重みの種類に応じて精度を割り当て、圧縮前に重みを再調整する。Q3_K_MとQ4_K_MはXylolabsのQ6_K版を入力とした再量子化で、元のBF16チェックポイントからの直接量子化ではない。

## 収録ファイル

- モデルカード記載の配布サイズはIQ3_XXS 87.8 GB、Q3_K_MとQ3_K_M-norm096各107.49 GB、IQ4_XS-4.48bpw 122.58 GB、Q4_K_M 127.22 GB。IQ3_XXSは単一ファイル。分割版は各シャードを同じフォルダーに配置する。

## 実行条件

- モデルカードの実行例はLittle0o0/llama.cppのコミット0a054d0b02454c998e068381d15f3f6615bdd987をCUDA有効でビルドする構成。モデル取得にはhf CLI、ビルドにはGitとCMakeを使用する。必要なRAM・VRAMの具体的な最低容量は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、hf download nace-ai/Hy4-flash-GGUF IQ3_XXS/Hy4-flash-IQ3_XXS.gguf --local-dir models で取得する。指定コミットのllama.cppをGGML_CUDA=ONでビルドし、llama-cliに -m models/IQ3_XXS/Hy4-flash-IQ3_XXS.gguf を指定する。分割版では先頭シャードを指定する。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "Huihui GLM-5.3-Flash Abliterated GGUF"
genre: "model-serving"
url: "https://huggingface.co/huihui-ai/Huihui-GLM-5.3-Flash-abliterated-GGUF"
model: "huihui-ai/Huihui-GLM-5.3-Flash-abliterated-GGUF"
license: "mit"
downloads: 468470
likes: 552
created: "2026-09-26"
updated: "2026-10-09"
flags: ["low-quality", "unverified"]
risk_notes: "作者自身が「crude, proof-of-concept implementation」と説明し、安全フィルタが大幅に低減され、センシティブ・不適切な出力が生じうると警告している。 カードはllama.cppの実行例にUnslothのllama.cpp PRへの言及を残す一方、同カードの更新欄では最新llama.cppがベースモデルを公式サポートすると記載している。対象GGUFで必要な実装版・条件はカードから確定できない。必要メモリや実行性能も独立確認していない。"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/NFT_Chen/status/2122078789715014060"]
fetched_at: "2026-12-19T21:13:09+00:00"
---

# Huihui GLM-5.3-Flash Abliterated GGUF

## 出来ること

- 作者のモデルカードによると、本配布物はzai-org/GLM-5.3-FlashをabliterationしたGGUFで、拒否応答を取り除く概念実証として作成された。カードは安全フィルタの低減によるセンシティブ、物議を醸す、または不適切な出力の可能性を警告している。これらは作者の説明であり、独立した効果・品質評価ではない。

## 目的・背景

- 元投稿は複数のローカルモデル配布物を紹介し、Hugging Face CLIでのダウンロード形式を示している。ここでは投稿中のGLM-5.3-Flash Abliteratedリンクに対応する、指定済みのhuihui-ai配布物を扱う。元投稿にあるクラウド規則やファイル保有に関する主張は投稿者の意見で、確認済みの効果として扱わない。

## 収録ファイル

- 作者はGGUFの由来をunsloth/GLM-5.3-Flash-GGUFと説明し、各量子化版の最初のファイルを更新したため最初のファイルだけをダウンロードすればよいと記載している。ファイル一覧や量子化サイズは変わる可能性があるため、取得時に配布ページを確認する。

## 実行条件

- 作者のカードはUD-Q4_K_XLの分割GGUFの先頭ファイルを指定し、llama-cliにコンテキスト長262144を渡す例を掲載している。例の直前にはUnslothのllama.cpp PRへの言及がある一方、カードの更新欄は最新llama.cppがベースモデルを公式サポートすると記載しており、この対象GGUFに必要な実装版は確定できない。必要メモリ、対応ハードウェア、速度は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 元投稿のダウンロード形式は `hf download OWNER/REPO --include "*Q4_K_M*" --local-dir ./MODEL`。対象リポジトリ名に置き換える形式として紹介されている。投稿の量子化フィルター `*Q4_K_M*` はこの配布物の特定ファイルを確認した指定ではなく、作者カードのllama.cpp例はUD-Q4_K_XLを使っている。

## 変更履歴

- 2026-12-19: 初回登録

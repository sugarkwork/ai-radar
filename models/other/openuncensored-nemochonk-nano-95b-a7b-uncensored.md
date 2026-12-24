---
name: "NemoChonk Nano 95B A7B Uncensored"
genre: "other"
url: "https://huggingface.co/OpenUncensored/NemoChonk-Nano-95B-A7B-Uncensored"
model: "OpenUncensored/NemoChonk-Nano-95B-A7B-Uncensored"
license: "other"
flags: ["unverified"]
risk_notes: "拒否率・MMLU等の比較値は配布者が記載したv1（rank-2、s=1）の測定で、このリポジトリのv2重みを独立に検証した結果ではない。"
downloads: 3573
likes: 248
created: "2026-12-17"
updated: "2026-12-23"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2133785830821134704"]
fetched_at: "2026-12-24T11:33:58Z"
---

# NemoChonk Nano 95B A7B Uncensored

## 出来ること

- Mistral 5 Nano Previewを基に、配布者が拒否応答を減らす目的で方向性アブレーションを適用したモデル。配布者の説明では、v2重みはblocks 8〜35の密な残差出力テンソル72個を編集し、画像エンコーダー、MTP drafter、ルーター、ルーティング済みMXFP4エキスパート等は元モデルと同一。モデルカード上のモデル形式は、画像入力に対応するImage-Text-to-Text。

## 目的・背景

- 配布者は、無害な入力への影響を抑えながら有害リクエストに対する拒否を減らすことを目的として記載。比較表の数値はv1重みでの配布者測定。v2の実用効果は独立に確認されていない。

## 収録ファイル

- 配布ページはMistralのリリースと同じ形式・ファイル構成として、consolidated safetensors、params.json、tekken.jsonを挙げる。また、編集方向と強度を含むabliteration_edit.safetensors、および重み再構築用apply_edit.pyについて説明している。実際のファイル一覧・容量は配布ページのFilesタブで確認すること。

## 実行条件

- 配布者の手順ではMistralのvLLM forkを使用し、H100、H200またはBlackwell GPU 1基で動作すると記載。例示コマンドはMistral形式のtokenizer/config/load、MTP 3トークン、reasoning/tool-call parserを指定し、max-model-lenを262144に設定する。これは配布者の記載であり、こちらでの実機確認はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者の例: `vllm serve OpenUncensored/NemoChonk-Nano-95B-A7B-Uncensored --tokenizer-mode mistral --config-format mistral --load-format mistral --speculative-config '{"method":"mtp","num_speculative_tokens":3}' --reasoning-parser mistral --tool-call-parser mistral --enable-auto-tool-choice --max-model-len 262144`。リクエストにはreasoning_effort（low/high/max）と、推奨設定temperature=1.0、top_p=1.0、min_p=0.005を指定する旨が記載されている。

## 変更履歴

- 2026-12-24: 初回登録

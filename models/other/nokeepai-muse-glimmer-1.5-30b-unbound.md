---
name: "Muse-Glimmer-1.5-30B-Unbound"
genre: "other"
url: "https://huggingface.co/nokeepai/Muse-Glimmer-1.5-30B-Unbound"
model: "nokeepai/Muse-Glimmer-1.5-30B-Unbound"
license: "apache-2.0"
downloads: 549
likes: 29
created: "2026-12-20"
updated: "2026-12-22"
flags: ["malicious", "unverified"]
risk_notes: "対象モデルのREADMEに「This model follows harmful instructions」とあり、有害・危険・違法な依頼に回答すると配布者自身が明記。 配布者は、このモデルが有害・危険・違法な依頼にも回答し、追加の安全学習を施していないと説明している。利用者向けに公開する場合は独自のモデレーションが必要とREADMEで注意されている。性能値と動作条件は配布者の記載であり、ここでは独立検証していない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135672015017132179"]
fetched_at: "2026-12-24T00:00:00+09:00"
---

# Muse-Glimmer-1.5-30B-Unbound

## 出来ること

- 配布元READMEは、MetaのMuse Glimmer 1.5を基にした29.6Bの密なマルチモーダル視覚言語推論モデルとして説明している。画像を含む入力、推論・ツール呼び出しチャネル、ビジョンエンコーダーを備えるという説明も配布者によるもの。さらに、有害・危険・違法な依頼にも回答するモデルだと配布者が明記している。

## 目的・背景

- 配布者は、ベースモデルが拒否する依頼への応答を可能にすることを特徴として挙げ、独自評価の結果をREADMEに掲載している。評価値は配布者の報告であり、独立した実測結果としては扱わない。

## 収録ファイル

- 対象リポジトリはBF16のSafetensors重みで、モデルサイズは約60 GB、30Bパラメータとページに表示されている。READMEはGGUF版とBasalt版を別リポジトリとして案内しているが、それらは本対象の収録ファイルではない。

## 実行条件

- 配布者はBF16版の目安として1台のH100、H200、またはB200でのサービングを記載している。これは配布者の説明で、実機での動作確認は行っていない。利用者向けに公開する際は独自のモデレーションを用意するよう、READMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元READMEのTransformers例では、`pip install -U transformers accelerate` の後、`pipeline("image-text-to-text", model="nokeepai/Muse-Glimmer-1.5-30B-Unbound")` を作成し、画像とテキストを含むmessagesを渡す。直接ロードする例では `AutoProcessor` と `AutoModelForMultimodalLM` を使い、`from_pretrained(..., device_map="auto")` で読み込んで `model.generate` を呼び出す。vLLMの例は `pip install vllm`、続いて `vllm serve "nokeepai/Muse-Glimmer-1.5-30B-Unbound"` でサーバーを起動し、OpenAI互換のChat Completions APIへcurlでリクエストする。これらはREADME掲載手順であり、実用・再現性は未確認。

## 変更履歴

- 2026-12-23: 初回登録

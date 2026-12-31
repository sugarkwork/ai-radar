---
name: "Huihui-Qwen3.8-Flash-Next-abliterated"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated"
model: "huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated"
license: "other"
downloads: 1828
likes: 69
created: "2026-09-29"
updated: "2026-10-01"
flags: ["unverified"]
risk_notes: "モデルカードの表示は180B paramsですが、ベースモデルの公式カードは125Bに加えてn-gram embedding 51BとMTP 4Bを記載しており、パラメータ数の数え方を確認できません。入力データのlicenseはotherですが、配布ページはqwen-community-1.0と表示しています。配布ページはこのモデルを実験的な概念実証と説明しており、品質・実用性は独立確認されていません。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2125893681244782836"]
fetched_at: "2026-12-31T08:58:26.825864+00:00"
---

# Huihui-Qwen3.8-Flash-Next-abliterated

## 出来ること

- 作者のモデルカードによると、ベースモデルQwen3.8-Flash-Nextにabliterationを適用したモデルです。Hugging Face Transformersでの画像付き入力例と、vLLM・SGLangでサーバーを起動する例が掲載されています。作者は安全フィルタリングが大幅に低減されていると説明し、不適切な出力の可能性と出力確認を案内しています。性能維持や拒否低減の程度は独立検証されていません。

## 目的・背景

- 作者は、TransformerLensを使わずに拒否を取り除くための粗い概念実証として説明しています。モデルカードでは研究・テスト・管理された環境での利用を推奨し、本番や一般公開用途への直接利用を避けるよう案内しています。

## 収録ファイル

- 配布ページにはSafetensors形式と記載されています。GGUF版がこの配布物に含まれることは確認できません。

## 実行条件

- 配布ページの例ではTransformersとAccelerate、またはvLLM／SGLangを使用します。必要なGPU・メモリ量などの具体的な推奨要件は確認できません。ベースモデル公式カードでは125Bパラメータに加えて51Bのn-gram embeddingと4BのMTPを記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、Transformersのpipelineにタスクimage-text-to-textとモデルIDを指定する方法、またはAutoProcessorとAutoModelForMultimodalLMで読み込んでgenerateする方法が示されています。vLLMでは `vllm serve huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated` の起動例があります。実行に必要な環境を用意していないため、動作は確認していません。

## 変更履歴

- 2026-12-31: 初回登録

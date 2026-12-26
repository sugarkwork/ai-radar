---
name: "OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored"
genre: "model-serving"
url: "https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored"
model: "OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿のMMLU「89.0%→89.8%」はモデルカードの評価表と一致しない。カードでは300問・thinking off・greedyでベース83.7%、本モデル83.0%。100万トークンのコンテキストとツール呼び出し対応は、確認したモデルカード内に根拠を確認できなかった。APIの料金・利用上限も不明。"
downloads: 11060
likes: 981
created: "2026-12-14"
updated: "2026-12-23"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2132634900851490850"]
fetched_at: "2026-12-26T11:49:58.881758+00:00"
---

# OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored

## 出来ること

- DeepSeek-V4.1-Flash-1214をベースにしたモデル重み。モデルカードには、Transformersの画像・テキスト入力例、vLLMおよびSGLangでのサーバー起動例、OpenUncensored APIの利用例がある。カード掲載の開発元評価では、拒否率の低下や有害依頼への回答率を報告。一方、同カードのMMLU評価はベース83.7%、本モデル83.0%（300問、thinking off、greedy）。数値は開発元の報告で、独立評価ではない。

## 目的・背景

- 作者OpenUncensoredは、ベースモデルを編集してuncensored版として公開したと説明している。カードには通常のプロンプトへの出力変化をKL divergenceで測った値と、その測定条件も記載されている。

## 収録ファイル

- Safetensors形式のモデル重み、README、LICENSE、chat_template.jinja、bake_report.jsonなど。モデルページは763B parametersと記載。

## 実行条件

- Hugging FaceのREADMEにはTransformers、vLLM、SGLang、Docker Model Runnerを使う例がある。具体的な最低GPUメモリや推奨ハードウェアは確認できず、モデルページのサイズ表示は510 GB。ローカル実行の可否・性能は環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例では、Transformersで`pipeline("image-text-to-text", model="OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored")`を作成し、画像とテキストを含むmessagesを渡す。vLLMでは`vllm serve "OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored"`で起動する例がある。OpenUncensored APIの例はBearer APIキーを要求する。

## 変更履歴

- 2026-12-26: 初回登録

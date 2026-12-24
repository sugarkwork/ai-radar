---
name: "Maxwell-V1.0-Flash Heretic SmoothQuant + GPTQ W8A8 INT8"
genre: "other"
url: "https://huggingface.co/akumaburn/Maxwell-V1-Flash-heretic-SmoothQuant-W8A8-INT8"
model: "akumaburn/Maxwell-V1-Flash-heretic-SmoothQuant-W8A8-INT8"
license: "apache-2.0"
flags: ["malicious", "unverified"]
risk_notes: "モデルカードに安全性調整を意図的に除去し、有害・危険・違法・非倫理的な要求にも応答し、モデレーションがないと明記。 安全性調整を意図的に除去したモデルで、モデルカードは有害・違法・危険な要求にも応答し、コンテンツモデレーションがないと説明している。vLLMでの当該ビルドの実機ロードは未実施。タスクベンチマークの維持も確認されていない。"
downloads: 79
likes: 1
created: "2026-11-17"
updated: "2026-11-17"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2123024814134743515"]
fetched_at: "2026-12-24T04:24:12.883332+00:00"
---

# Maxwell-V1.0-Flash Heretic SmoothQuant + GPTQ W8A8 INT8

## 出来ること

- Maxwell-V1-Flash-hereticのBF16版を基に、SmoothQuantをBF16重みに折り込んでからGPTQ W8A8 INT8量子化したモデル。モデルカードでは、Ampere世代（SM 8.0）のGPUでネイティブFP8が使えない場合のサービング向けとしている。重みはチャネル単位対称INT8、活性値はトークン単位動的INT8。カード記載の量子化忠実度評価では、WikiText-2の指定条件で量子化のみのKL平均0.101、top-1一致率87.8%。これは配布者が示す評価で、タスク性能の維持を示すものではない。

## 目的・背景

- 配布者の説明では、量子化によってモデルの数値表現を変更し、Ampere級GPUでの実行を想定。安全性調整は意図的に除去されており、カードでは解釈可能性・安全性研究、レッドチーミング、評価用途を挙げている。

## 収録ファイル

- Safetensors形式。カードではモデルサイズを37Bパラメータとし、F32・BF16・I8のテンソルを表示。remote code、tokenizer、chat template、generation config、LICENSEは元ソースと同一で、config.jsonにはquantization_configを追加したと説明している。

## 実行条件

- カード記載のサービング例は、Maxwell対応のベンダー製vLLMイメージ maxwellmodel/vllm-openai:v0.30.0 を使用。stock vLLMにはMaxwellが含まれないと記載。Ampere級GPU（SM 8.0）を想定し、単一64GBカードに収まるとの説明がある。配布者は当該ビルドをvLLMで実機ロードしていないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、まず `hf download akumaburn/Maxwell-V1-Flash-heretic-SmoothQuant-W8A8-INT8 --local-dir "$PWD/Maxwell-V1-Flash-heretic-W8A8"` で取得し、続いて `docker run --rm --init --gpus all --shm-size 8g --network host -v "$PWD/Maxwell-V1-Flash-heretic-W8A8":/models/Maxwell-V1-Flash-heretic-W8A8:ro --entrypoint vllm maxwellmodel/vllm-openai:v0.30.0 serve /models/Maxwell-V1-Flash-heretic-W8A8 --trust-remote-code --block-size 128 --tensor-parallel-size 1 --reasoning-parser qwen3 --enable-auto-tool-choice --tool-call-parser qwen3_coder` を実行する手順。コマンドはカード掲載内容の要約であり、実行・動作確認はしていない。

## 変更履歴

- 2026-12-24: 初回登録

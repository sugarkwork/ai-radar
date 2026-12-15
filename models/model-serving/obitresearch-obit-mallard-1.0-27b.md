---
name: "Obit Mallard 1.0-27B"
genre: "model-serving"
url: "https://huggingface.co/obitresearch/Obit-Mallard-1.0-27B"
model: "obitresearch/Obit-Mallard-1.0-27B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "262K時のメモリ値やベンチマークは配布者による報告で、独立した再現確認はしていない。RTX 30/40系などのコンシューマーGPUでの実測は配布ページ上で未確認。多言語品質も未測定で、日本語対応は不明。GGUFは通常版llama.cppでは動かず、配布者のMallard対応ビルドが必要。"
downloads: 23871
likes: 23
created: "2026-11-30"
updated: "2026-12-01"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2127694813172814016"]
fetched_at: "2026-12-15T08:03:38Z"
---

# Obit Mallard 1.0-27B

## 出来ること

- Qwen3.8-27Bを変換したテキスト生成モデル。配布者は、262,144トークン時のKVキャッシュを3.32 GB、UD-Q4_K_XLの重みとキャッシュの合計を実行時バッファを除いて約20.7 GBと記載。これは配布者の説明値で、GPU上での独立実測ではない。配布者の比較表ではMMLU-Proが80.8から83.4、HumanEval+が91.46から94.51に上がる一方、GPQA Diamondは89.90から87.88、IFEval strictは94.0から89.5。比較条件や他のベンチマーク値はモデルカードを参照。

## 目的・背景

- 配布者の説明によると、Qwen3.8-27Bの全層を再学習した新規事前学習モデルではなく、16のfull-attention層のKV表現を低ランク潜在表現と疎なAttentionに変換し、KVキャッシュ容量を削減したモデル。残りの構造・重みは維持するとしている。

## 収録ファイル

- モデルカード記載のファイルは、bf16 safetensors重み（14分割、合計53.9 GB）、設定・tokenizer関連ファイル、参照用PyTorch実装、形式仕様FORMAT.md、チェックサム類、複数量子化形式のGGUF。推奨として記載されたUD-Q4_K_XLのGGUFは17.39 GB。

## 実行条件

- Transformers参照実装はtransformers 5.22.2、torch 2.7.1（CUDA 12.6）、accelerate 1.15、80 GB H100でテストしたと配布者が記載。bf16重みは53.9 GBで、80 GB GPUが必要との説明。GGUFはMallard対応の専用llama.cppビルドが必要で、通常のllama.cppやllama.cppベースのアプリでは未対応と記載。配布者報告では、24 GBカードでUD-Q4_K_XLを使う場合、262K・4スロット設定で約20.3 GiB。コンシューマーGPU実測は未掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformers参照実装: `pip install "transformers>=5.22" accelerate` の後、`AutoTokenizer.from_pretrained("obitresearch/Obit-Mallard-1.0-27B")` と `AutoModelForCausalLM.from_pretrained(..., trust_remote_code=True, dtype=torch.bfloat16, device_map="auto")` で読み込む。配布者はtrust_remote_code=Trueが必要と説明。GGUF: モデルカードの手順では `https://github.com/ObitDevelopment/obit_llama.cpp` のmallardブランチをビルドし、`hf download obitresearch/Obit-Mallard-1.0-27B Obit-Mallard-1.0-27B-UD-Q4_K_XL.gguf --local-dir .` で対象GGUFを取得、`build/bin/llama-server -m Obit-Mallard-1.0-27B-UD-Q4_K_XL.gguf --port 8080` で起動する。配布者の実行例であり、この候補の環境では再現確認していない。

## 変更履歴

- 2026-12-15: 初回登録

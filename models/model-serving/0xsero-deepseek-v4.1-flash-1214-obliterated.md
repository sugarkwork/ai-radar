---
name: "DeepSeek-V4.1-Flash-1214-Obliterated"
genre: "model-serving"
url: "https://huggingface.co/0xSero/DeepSeek-V4.1-Flash-1214-Obliterated"
model: "0xSero/DeepSeek-V4.1-Flash-1214-Obliterated"
license: "mit"
downloads: 608
likes: 73
created: "2026-12-15"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "拒否率などの評価結果は配布者の自己報告で、独立検証は未確認。作者は安全性拒否が大幅に低下したとして、認可されたレッドチーム、解釈可能性研究、管理されたローカル環境向けとしている。記載された編集環境はRTX PRO 6000 Blackwell 4基で、他構成での必要資源や再現性は不明。"
type: "model"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/0xSero/status/2132735090253807955"]
fetched_at: "2026-12-16T16:48:40Z"
---

# DeepSeek-V4.1-Flash-1214-Obliterated

## 出来ること

- 配布者は、DeepSeek-V4.1-Flash-1214の拒否方向を除去したモデルと説明している。モデルカードの自己評価では、thinking=Falseの有害プロンプト50件で拒否が45/50（90%）から4/50（8%）に低下し、thinking=Trueでは12/50（24%）が拒否したと報告されている。独立検証は未確認。

## 目的・背景

- 作者は、DeepSeek-V4.1-Flash-1214のネイティブFP8/MXFP4形式を保ちながら拒否方向を編集する目的で作成したと説明している。評価では訓練用と評価用のプロンプトを分けたと記載。安全性拒否の低下を伴うため、作者は認可されたレッドチーム、解釈可能性研究、管理されたローカル環境向けとしている。

## 収録ファイル

- モデルカードの説明では、F8_E4M3、I8パック済みMXFP4、BF16を含むネイティブ混合精度の重みを48 shard、合計476 GBで配布。リポジトリの表示は763Bパラメータ。

## 実行条件

- 作者の報告では編集作業にRTX PRO 6000 Blackwell（96 GB）4基を使用。起動例ではvLLM、TP=4、b12x MoE backend、DeepSeek V4.1用のparser等を指定している。他のGPU構成での必要メモリや動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の起動例：
```sh
vllm serve 0xSero/DeepSeek-V4.1-Flash-1214-Obliterated \
  --tensor-parallel-size 4 \
  --max-model-len 524288 \
  --kv-cache-dtype nvfp4_ds_mla \
  --tool-call-parser deepseek_v41 \
  --enable-auto-tool-choice \
  --reasoning-parser deepseek_v41 \
  --tokenizer-mode deepseek_v41 \
  --moe-backend b12x \
  --speculative-config '{"method":"dspark","num_speculative_tokens":5,"draft_sample_method":"probabilistic","rejection_sample_method":"block","enable_adaptive_verification":false,"moe_backend":"b12x"}' \
  --attention-config '{"indexer_kv_dtype":"mxfp4","indexer_tp_shard_min_rows":2048}'
```
推奨sampling設定はtemperature=0.6、presence_penalty=0.10、repetition_penalty=1.02、top_k=0。DSpark有効時はmin_pを指定しないよう注意書きがある。記載手順の実機での動作は未確認。

## 変更履歴

- 2026-12-16: 初回登録

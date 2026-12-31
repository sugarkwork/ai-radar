---
name: "LastKV-H3"
genre: "video-gen"
url: "https://huggingface.co/ZefanCai/LastKV-H3"
model: "ZefanCai/LastKV-H3"
license: "mit"
downloads: 0
likes: 7
created: "2026-12-29"
updated: "2026-12-30"
flags: ["unverified"]
risk_notes: "配布者は60秒時点で最大33.3倍のKVキャッシュ圧縮と画質・時間的一貫性の維持を説明しているが、独立した再現・実測は未確認。必要GPUメモリや対応GPUの具体的な条件もページに記載がない。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/toyxyz3/status/2138426121180053937"]
fetched_at: "2026-12-31T06:29:09.303361+00:00"
---

# LastKV-H3

## 出来ること

- 配布者の説明では、LastKVを使う自己回帰型の動画拡散Transformer。最終層の履歴KV状態を共有し、利用例ではKVキャッシュ付き推論を行う。ページは60秒時点で最大33.3倍のKVキャッシュ圧縮と、視覚的忠実度・時間的一貫性の維持を主張しているが、独立した確認結果ではない。

## 目的・背景

- 50層のTransformerで履歴KVキャッシュを共有し、長時間動画生成時のKVメモリ使用量を抑える設計として説明されている。配布者の比較では60秒時点のKVメモリが標準的な50層Full-KV構成の216.1 GiBに対し7.34 GiB。比較条件や独立評価の詳細はこのモデルカードの記載範囲を参照。

## 収録ファイル

- モデルカードによると、EMA重みはsafetensors 15 shard、736 tensors、合計66.28 GB（61.73 GiB）。BF16のTransformerブロックとFP32の境界・timestep・RoPE投影を含む。

## 実行条件

- 配布者の利用例はCUDAデバイスとBF16を指定し、standaloneのlastkv PyTorch + Triton推論エンジンを使用する。diffusers依存は不要と説明されている。単一GPUおよびTensor Parallelのtp_size=2, 4, 8をサポートすると記載。必要GPUメモリ、対応GPU型番、入力データの準備条件はページで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載の利用例では `lastkv.models.video_h3.LastKVH3Model.from_pretrained("ZefanCai/LastKV-H3", is_akv=True, device="cuda", dtype=torch.bfloat16)` で読み込み、`forward_cached` と `extend_cache` でキャッシュ付き推論を行う。例には `video_states`、`text_embeds` などの入力が示されるが、それらの生成・前処理手順はこのページの掲載範囲では確認できない。

## 変更履歴

- 2026-12-31: 初回登録

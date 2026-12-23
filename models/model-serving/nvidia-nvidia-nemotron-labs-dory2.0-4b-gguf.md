---
name: "NVIDIA Nemotron-Labs Dory2.0 4B GGUF"
genre: "model-serving"
url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "公式カードの詳細手順はDory2.0対応ブランチの利用を案内する。自動生成の利用案内にはllama.cppとOllamaのコマンドもあるが、標準リリースでの反復数変更対応は確認できない。8GB GPUへの全量収容と実際の速度は不明。Qwen3.6 35B-A3Bへの優位性は一部の評価項目に限られる。"
model: "nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF"
downloads: 3037
likes: 51
created: "2026-12-22"
updated: "2026-12-22"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hiwise_aigc/status/2135658848337977662"]
fetched_at: "2026-12-23T13:04:21Z"
---

# NVIDIA Nemotron-Labs Dory2.0 4B GGUF

## 出来ること

- 4Bパラメータの文章生成・推論モデル。共有層を1～4回反復し、推論時の計算量を調整できる。公式カードは最大256Kトークンのコンテキストを記載する。NVIDIAの単回評価では4回反復時のAIME25は94.6、AA-LCRは73.0で、Qwen3.6 35B-A3Bの92.0、68.5を上回った。SWE-bench Verifiedでは65.5対69.9だった。

## 目的・背景

- 同じ重みを再利用してパラメータを増やさずに計算量を調整する。NVIDIAは全ベンチマーク平均で4回反復時の出力トークン数が1回時より44%少なかったと報告する。last-loop KVキャッシュを有効にすると、注意層のKVメモリを1回分に抑えられる。総VRAMが一定になる保証はない。

## 収録ファイル

- 対象はNVIDIA公式のBF16 GGUF配布リポジトリ。別配布のBF16版とNVFP4版はこのGGUFファイルの量子化版として扱わない。ライセンスはOpenMDW-1.1で、公式カードは商用・非商用利用可能と記載する。

## 実行条件

- 公式カードはllama.cppまたはvLLMを案内し、詳細手順ではDory2.0対応ブランチを指定する。vLLMの例は別配布のBF16チェックポイントを使用する。モデル重みに加えてKVキャッシュ等のメモリが必要。メモリが限られる場合は最大コンテキスト長を下げる。

対応言語: 公式カードは文章生成の対応言語として英語を記載する。日本語対応の明示は確認できない。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードのllama.cpp手順に従って対応ソースをビルドする。利用案内の端末実行例は `llama cli -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16`。サーバー起動例は `llama serve -hf nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF:BF16`。対応するvLLM環境では `--hf-overrides` の `n_recurrent_loops` を変更し、KVキャッシュを1回分に抑える場合は `recurrent_kv_cache_mode` を `last_loop` に設定する。

## 変更履歴

- 2026-12-23: 初回登録

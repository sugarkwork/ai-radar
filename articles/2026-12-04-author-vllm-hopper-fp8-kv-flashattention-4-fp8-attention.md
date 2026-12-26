---
name: "vLLM: Hopper上のFP8 KVキャッシュでFlashAttention 4のネイティブFP8 Attentionを使う変更"
genre: "model-serving"
url: "https://github.com/vllm-project/vllm/pull/63139"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "性能・精度の数値はPR著者が記載した特定構成での検証結果で、独立再現は未確認。対象はH200上のgemma-4-31B-it-FP8など記載された条件であり、他GPUやモデルへの一般化は確認されていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2136728118606053843"]
fetched_at: "2026-12-26T09:37:55.880763+00:00"
---

# vLLM: Hopper上のFP8 KVキャッシュでFlashAttention 4のネイティブFP8 Attentionを使う変更

## テーマ

- vLLMで、SM90（Hopper）かつFP8 E4M3 KVキャッシュを使う場合に、FlashAttention 4（FA4）のネイティブFP8 forwardを利用する変更。PRにはGemma 4のsliding-window層（head dim 256）でQをFP8化してネイティブFP8 forwardを使い、full-attention層（head dim 512）では既存のBF16 QによるFP8-KV経路を維持する説明がある。

## 著者の主張

- PR著者の報告では、H200 1基、gemma-4-31B-it-FP8、8k入力・1k出力ベンチマークで出力スループットがmainの819.2 tok/sから979.3 tok/s（1.20倍）になった。GPQA Diamond、AIME 2025、MMLU-Pro、GSM8kの評価値はmainおよびBF16とノイズ範囲内で一致するとしている。

## 裏取り・注意点

- PR本文は、FA3からFA4へ切り替える条件としてSM90、FP8 E4M3 KVキャッシュ、対応head size（64、96、128、192、256）、同一のV head size、softcapなし、batch invarianceなしを挙げ、明示指定されたflash_attn_versionは維持すると説明している。ベンチマークは同一GPUで各行3回の中央値、失敗リクエストなしと記載。数値はPR内の著者報告であり、独立した再測定や別環境での再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- vLLM公式リポジトリのPR本文。実装条件、再現用の評価サーバー設定例、性能・精度の表を掲載。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "Optimizing Kimi K3.1 Pro on NVIDIA Vera Rubin: Up to 8× the Throughput of GB300"
genre: "model-serving"
url: "https://vllm.ai/blog/2026-12-10-kimi-k31-pro-vera-rubin"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "性能値や改善幅は記事著者がSemiAnalysis AgentX／InferenceXの結果として報告したもの。独立した再測定はこの確認では行っていない。記事が説明するベンチマーク条件を離れた環境での再現性も未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/OLDPANN/status/2136118738244210949"]
fetched_at: "2026-12-24T20:07:49.138827+00:00"
---

# Optimizing Kimi K3.1 Pro on NVIDIA Vera Rubin: Up to 8× the Throughput of GB300

## テーマ

- vLLMとDynamoを使ったKimi K3.1 ProのNVIDIA Vera Rubin NVL72向け推論最適化。記事は、フェーズごとに並列化方式を変える方法、データ並列の負荷分散、Mooncakeを使うKVキャッシュ拡張、Rubin向けカーネル最適化を説明する。

## 著者の主張

- 著者はSemiAnalysis AgentX上で、同じユーザーあたり238 tokens/sのインタラクティビティ条件において、Vera Rubin NVL72がGB300 NVL72比でGPUあたり最大8.08倍、103.5K tokens/sのスループットを達成したと報告。ピークは175.8K tokens/s/GPU、単一リクエストは885 tokens/s/userとしている。主な手順・構成の説明は、低負荷と高負荷でprefill／decodeの並列化を切り替えること、dense weightsをDWDPで分割してprefillメモリを空けること、負荷と文脈長を考慮したルーティングおよびstep時間予算で負荷を均すこと、余剰HBMをMooncakeのグローバルKVプールに加えること、Rubinのdie配置に合わせてMegaMoEとKDA decodeを最適化すること。これらの性能値・改善幅は記事著者による報告であり、独立実測値として扱わない。

## 裏取り・注意点

- 記事本文で、DEP8では専門家重み約180 GiBとdense weights 68 GiBの複製がメモリ制約になること、DWDPではdense weightsをGPU間で分割し2層先読みすること、低並列度ではTP16 + DCP16、高並列度ではDP8 × (TP4 + DCP4)とEP32を使うことなど、構成と判断理由が具体的に説明されている。記事はDPLBによるP99 TTFT 45%減、スケジューラ変更によるprefill throughput 10–14%増、KVプール2,752 GiB増・prefix-cache hit rate 95.5%、カーネルの改善値も報告する。これらは記事内の条件に結び付いた著者報告であり、別環境での実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- vLLM公式ブログ記事。著者表記はNVIDIA、Inferact、vLLM Team。記事中でSemiAnalysis AgentXおよびInferenceXのベンチマークに言及。

## 変更履歴

- 2026-12-24: 初回登録

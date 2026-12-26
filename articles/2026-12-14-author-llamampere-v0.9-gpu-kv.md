---
name: "LlamAmpere v0.9のマルチGPU推論、KVキャッシュ、ベンチマークに関する開発者投稿"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yku7yu/llamampere_v09_uncensored_swift_qwen4_890_tps_for/"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "性能値・品質評価は投稿者およびリポジトリREADMEの公表値であり、独立した再測定は未確認。投稿は現在Reddit上で削除表示だが、取得できた投稿本文と投稿日時メタデータを確認した。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132779208917070185"]
fetched_at: "2026-12-26T10:45:00.918330+00:00"
---

# LlamAmpere v0.9のマルチGPU推論、KVキャッシュ、ベンチマークに関する開発者投稿

## テーマ

- LlamAmpere v0.9での長文脈推論、マルチGPU実行、KVキャッシュの扱いと、投稿者が報告するベンチマーク結果。

## 著者の主張

- 投稿者は、sparse-attention構成でGPUメモリを超えるKVキャッシュをRAMへ段階的に退避し、ホットな部分を入れ替えるdynamic tiered KV cachingを説明している。複数ユーザーにはモデル全体を複製して並列処理するReplica modeを追加したとし、例として2台のRTX 3090でQwen4 35B-A3Bの4ユーザー設定における約890 token/sを挙げる。また、GPU間P2P通信の実験的対応はLinux限定で、リポジトリに設定手順があるとしている。これらの機能説明と性能値は投稿者の記述。

## 裏取り・注意点

- 対象リポジトリのREADMEは、RTX 30シリーズ向け最適化、Dynamic Tiered KV、Replica、Linux・Windows等の対応を記載し、Qwen4の2台のRTX 3090・4ユーザー設定で893 token/sを掲載している。READMEはベンチマーク条件として約96K〜100K入力、温度1.0、5,120-tokenの応答、4-bit SJ-KVaRN KV cacheを示す。投稿本文の約890 token/sは投稿者による報告であり、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 開発者投稿: https://www.reddit.com/r/LocalLLaMA/comments/1yku7yu/llamampere_v09_uncensored_swift_qwen4_890_tps_for/
公式リポジトリREADME: https://github.com/JakeATX/llamAmpere

## 変更履歴

- 2026-12-26: 初回登録

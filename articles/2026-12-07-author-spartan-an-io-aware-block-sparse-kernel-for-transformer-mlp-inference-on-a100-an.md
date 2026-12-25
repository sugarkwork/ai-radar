---
name: "Spartan: An IO-Aware Block-Sparse Kernel for Transformer MLP Inference on A100 and H100"
genre: "article"
url: "https://arxiv.org/abs/2612.12081"
published: "2026-12-07"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136364839652020270"]
fetched_at: "2026-12-25T08:08:11.640425+00:00"
---

# Spartan: An IO-Aware Block-Sparse Kernel for Transformer MLP Inference on A100 and H100

## テーマ

- SwiGLUのMLP向けに、保持する重みブロックを連続配置し、gate・up射影と活性化を融合するTritonカーネルの設計。A100とH100で密行列演算や2:4疎行列演算などと比較する。

## 著者の主張

- 著者らはQwen3-8Bのバッチ1のデコードで、MLPの50～80%疎化時にH100で21～40%、A100で33～57%のスループット向上を報告している。Qwen3-1.7Bの同予算での精度回復比較では、2:4疎化とニューロン単位の枝刈りが優位だったとも述べている。

## 裏取り・注意点

- arXivの論文ページで手法、比較対象、著者の報告値を確認。性能値は著者の測定結果であり、独立実測は未実施。unverified。実用性・再現性は未確認。デコードの結果を他のバッチサイズやモデルへ一般化する際は注意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Nadim Isaac、Nikhil Raman。arXiv:2612.12081。初回投稿2026-12-07、v2更新2026-12-23。https://arxiv.org/abs/2612.12081

## 変更履歴

- 2026-12-25: 初回登録

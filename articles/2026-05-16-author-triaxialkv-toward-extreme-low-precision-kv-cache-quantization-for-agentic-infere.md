---
name: "TriAxialKV: Toward Extreme Low-Precision KV-Cache Quantization for Agentic Inference Tasks"
genre: "article"
url: "https://arxiv.org/abs/2605.17170"
published: "2026-05-16"
flags: ["unverified"]
risk_notes: "論文記載の性能値は著者らの実験報告であり、独立した再現確認は未実施。実用環境での再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/arnaudmercier/status/2123851314006196368"]
fetched_at: "2026-12-26T04:04:03.618368+00:00"
---

# TriAxialKV: Toward Extreme Low-Precision KV-Cache Quantization for Agentic Inference Tasks

## テーマ

- エージェント推論向けに、KVキャッシュの各トークンを時間的な新しさ・モダリティ・意味的役割の3軸でタグ付けし、INT2/INT4の混合精度を割り当てる量子化手法とサービングシステムを扱う。

## 著者の主張

- 著者らは、校正データでタグごとの注意出力誤差を測定し、メモリ予算内でビット幅を割り当てる手順を記載している。実装では混合精度メモリプールとTritonの融合decodeカーネルを使うと説明。Qwen3-VL-32BをOSWorldで評価し、BF16 KVキャッシュのSGLangと精度を合わせつつ、KVキャッシュ容量4.5倍、エンドツーエンドスループット30%向上を報告している。これらは論文中の著者らの報告値。

## 裏取り・注意点

- arXiv本文で方法と評価条件の記述を確認。記載された数値の独立再現や、別環境での実用性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび同ページから開いた論文本文。

## 変更履歴

- 2026-12-26: 初回登録

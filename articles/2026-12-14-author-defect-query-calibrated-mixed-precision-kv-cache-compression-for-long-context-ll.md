---
name: "DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving"
genre: "article"
url: "https://arxiv.org/abs/2612.22714"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "圧縮率・速度向上・品質評価は論文著者による報告で、独立した再現確認は未実施。実用環境での動作・再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2133784703606108547"]
fetched_at: "2026-12-24T10:48:54.155896+00:00"
---

# DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving

## テーマ

- 長文脈LLM推論で容量・帯域を消費するKVキャッシュを、RoPEの2次元ペア単位のコードブックと混合精度で圧縮する手法DEFECTを扱う。

## 著者の主張

- 論文では、オフライン校正で各RoPEペアについて1・2・4・8ビットのコードブックを学習し、クエリのエネルギーと再構成誤差を使ってモデル全体のビット幅を予算内で割り当てる。実行時はペア単位のラベルを保存し、Tritonの融合デコーダでキーを復元しながらAttentionを計算する。著者らはKVキャッシュ2.13 BPE、BF16比7.33倍の保存量削減、単一NVIDIA A800で大きなバッチ時に最大1.59倍の推論高速化を報告している。

## 裏取り・注意点

- arXiv論文本文には、校正データ、コードブック学習、動的計画法による割り当て、キャッシュ形式、融合デコードの手順と実験設定が記載されている。数値結果は著者らの評価報告であり、独立実測や実用環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文・要旨: https://arxiv.org/abs/2612.22714

## 変更履歴

- 2026-12-24: 初回登録

---
name: "Expert Tiering on Unified Memory: Running a 188 GB Mixture-of-Experts Model on a 128 GB GPU Workstation"
genre: "article"
url: "https://arxiv.org/abs/2612.15161"
published: "2026-12-09"
flags: []
type: "article"
added: "2026-12-12"
first_seen: "2026-12-12"
risk_notes: ""
sources: ["https://x.com/philomyu/status/2131282337497514449"]
fetched_at: "2026-12-12T05:40:06.071336+00:00"
---

# Expert Tiering on Unified Memory: Running a 188 GB Mixture-of-Experts Model on a 128 GB GPU Workstation

## テーマ

- 統合メモリを持つDGX Sparkで、メモリ容量を超える188 GBのQwen3.8-Flash-Next（Q8_0）を推論するためのエキスパート階層化設計を扱う論文。対象はStrataエンジン上のMoE推論。

## 著者の主張

- 著者らは、DRAM内のエキスパートを単一コピーにし、GPUが常駐エキスパートを計算している間に、欠けたエキスパートをNVMe SSDからGPUが直接読める登録済みホスト領域へバッファなしで読み込む設計を説明する。次層のルーティング予測を使って読み込みを1層早く開始し、MTPの複数トークン検証中にも読み込みと計算を重ねる。論文の評価では、エキスパートの60%を常駐させMTPを有効にした条件で30.0 tokens/s、82 GiB使用と報告している。これらは論文著者による評価結果であり、独立実測ではない。

## 裏取り・注意点

- 論文本文は具体的な設計・実装と評価条件を記載しているため、記事そのものを手順・技術情報の出典として登録。論文に記載された設計説明と著者らの性能・出力一致の報告を区別して読むこと。記載された性能が他の環境で再現するか、一般的な実運用で有効かは未確認。論文はIEEEへの投稿中と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文の要旨・本文。https://arxiv.org/abs/2612.15161

## 変更履歴

- 2026-12-12: 初回登録

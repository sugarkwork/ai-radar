---
name: "QUASAR: Lowering the Loss Floor of Quantization-Aware Training with Loss-Aware Reconstruction"
genre: "article"
url: "https://arxiv.org/abs/2608.13966"
published: "2026-08-14"
flags: ["unverified"]
risk_notes: "投稿文のQwen4-35B-A3B GGUFに関する個別ベンチマーク値、ファイルサイズ、GPUメモリ要件は論文本文で確認できていないため、論文の結果として扱わない。論文の評価結果も著者らの報告であり、独立再現は確認していない。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/LOREbeginning/status/2132262343585526116"]
fetched_at: "2026-12-14T22:40:22.433840+00:00"
---

# QUASAR: Lowering the Loss Floor of Quantization-Aware Training with Loss-Aware Reconstruction

## テーマ

- 量子化対応学習（QAT）で、学習中の重み再構成誤差が損失に与える影響を考慮する手法QUASARを提案する研究論文。

## 著者の主張

- 論文によると、QUASARは勾配二乗の指数移動平均を重みの重要度の近似として用い、候補となるクリッピング範囲を探索し、重要度で重み付けした最小二乗法で逆量子化パラメータを求める。著者らは4つのモデルファミリーとINT4・INT3・INT2・NVFP4で評価し、競合するQATやPTQのベースラインより損失や下流ベンチマークを改善したと報告している。INT2では数学的推論データに対し、最良のQATベースライン比で、量子化対応蒸留時に平均精度13.3ポイント、QAT時に10.9ポイント改善したと記載。これらは論文著者らの実験結果である。

## 裏取り・注意点

- 論文本文には手法の説明、理論的分析、実験設定と結果がある。投稿文にあるQwen4-35B-A3Bの個別GGUFの性能値や容量、VRAM要件は、この論文の記載として確認できない。モデル配布物の仕様や動作条件を示すものとして、この論文から推定しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（本文・要旨・投稿履歴）：https://arxiv.org/abs/2608.13966

## 変更履歴

- 2026-12-14: 初回登録

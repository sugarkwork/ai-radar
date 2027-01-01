---
name: "Rethinking Routing Exploration in Modern Mixture-of-Experts"
genre: "article"
url: "https://arxiv.org/abs/2610.22353"
published: "2026-10-15"
flags: ["unverified"]
risk_notes: "MirrorMoEの性能向上や論文中の実験結果は著者らの報告であり、独立した再現確認はしていません。追試に必要な実用条件・再現性は未確認です。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138965555549741141"]
fetched_at: "2027-01-01T13:38:56.028686+00:00"
---

# Rethinking Routing Exploration in Modern Mixture-of-Experts

## テーマ

- 共有エキスパートと細粒度エキスパート分割を併用したMixture-of-Experts（MoE）で、ルーティング探索がどう影響を受けるかを扱う論文。

## 著者の主張

- 著者らは、共有エキスパートがトークン表現の変動を小さくし、細粒度分割で増えたルーティング候補を探索しにくくするという問題を分析しています。提案手法MirrorMoEは、ルーティングロジットの符号反転に基づいて不要なルーティングエキスパートをトークン単位で抑制し、探索空間を調整すると説明されています。論文では複数規模のモデルでの事前学習・下流性能を報告しています。これらは論文内の著者報告です。

## 裏取り・注意点

- arXiv掲載の論文本文に、MoEの設定・分析指標・MirrorMoEの手法・数値実験が記載されています。性能結果の独立検証や実用環境での再現性は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・要旨・投稿履歴: https://arxiv.org/abs/2610.22353
論文本文: https://arxiv.org/html/2610.22353

## 変更履歴

- 2027-01-01: 初回登録

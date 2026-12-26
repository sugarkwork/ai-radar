---
name: "Mixture of Heterogeneous Grouped Experts for Language Modeling (MoHGE)"
genre: "article"
url: "https://arxiv.org/abs/2604.23108"
published: "2026-04-25"
flags: ["unverified"]
risk_notes: "約20%のパラメータ削減と性能維持は論文著者の報告であり、ここでは独立検証していない。投稿にあるQwen4-35B-A3Bの生成速度・PCIe転送量の数値は、この論文の結果として確認できない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2136796417259635096"]
fetched_at: "2026-12-26T15:57:10.248019+00:00"
---

# Mixture of Heterogeneous Grouped Experts for Language Modeling (MoHGE)

## テーマ

- Mixture of Experts（MoE）で、専門家のサイズを一律にせず、タスクの難しさや計算資源に応じた専門家グループを使う設計を扱う研究。

## 著者の主張

- 著者らは、二段階ルーティングと補助損失を用いるMoHGEを提案し、専門家グループの選択とGPU負荷の分散を行うと説明している。著者らの評価では、MoEと同等の性能を保ちながら総パラメータ数を約20%削減したとしている。

## 裏取り・注意点

- 論文は専門家サイズの不均一化に関する一次資料で、投稿の専門家サイズに関する問題提起に関連する。一方、投稿にあるルーター再学習、RX 9070 XTでの生成速度向上、PCIe転送量削減は本論文の記載として確認できず、別の手法・評価結果として扱う必要がある。数値は著者らの報告で、独立実測や実用環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。提出日、著者、要旨、コード公開の記載を確認。

## 変更履歴

- 2026-12-26: 初回登録

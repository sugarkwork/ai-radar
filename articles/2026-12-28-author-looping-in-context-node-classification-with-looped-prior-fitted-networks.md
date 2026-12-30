---
name: "Looping in Context: Node Classification with Looped Prior-Fitted Networks"
genre: "article"
url: "https://arxiv.org/abs/2612.45524"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2138334608965939705"]
fetched_at: "2026-12-30T21:15:23.305581+00:00"
---

# Looping in Context: Node Classification with Looped Prior-Fitted Networks

## テーマ

- グラフのノード分類に使うPrior-Fitted Network（PFN）について、層の深さが予測にどう関わるかを分析し、単一ブロックを反復するLooped NodePFNを提案する研究論文。

## 著者の主張

- 著者らは、NodePFNの12層モデルを23ベンチマークで調べた結果として、注意機構の枝は初層でラベルを伝え、後続層では冗長化・自己修復する一方、メッセージパッシングの枝は同類性の高いグラフで引き続き必要だったと報告している。提案手法は、勾配更新や追加パラメータなしで、保留ラベル付きノードを使いグラフごとに反復深度を選ぶ。著者らの報告では、パラメータ数が12層モデルの10分の1で平均スコア64.0%（比較モデル64.6%）、深度選択後の予測速度は最大5.1倍。ただし異類性の高いグラフでは精度が低下する。これらは論文要旨に記載された著者らの実験結果・主張。

## 裏取り・注意点

- arXivの論文ページで要旨と提出日を確認。手法や数値は著者らの報告に基づくもので、ここでは独立した再現・実機検証をしていない。実用上の再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.45524

## 変更履歴

- 2026-12-30: 初回登録

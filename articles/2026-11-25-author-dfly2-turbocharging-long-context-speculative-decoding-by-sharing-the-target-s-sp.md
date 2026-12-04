---
name: "DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity"
genre: "article"
url: "https://arxiv.org/abs/2611.34776"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "性能値は論文著者らが報告した実験結果であり、独立に検証したものではない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/NFT_Chen/status/2125888633454608800"]
fetched_at: "2026-12-04T11:32:58.858869+00:00"
---

# DFly2: Turbocharging Long-Context Speculative Decoding by Sharing the Target's Sparsity

## テーマ

- 長いコンテキストでの speculative decoding において、ドラフターが独自のKVキャッシュを持つコストを抑える方法を扱う。

## 著者の主張

- 著者らは、ターゲットモデルが保持するKVキャッシュと、各ターゲット層のインデクサーが選ぶ位置をドラフター層で共有する DFly2 を提案する。論文によると、この方式は独自のキャッシュやスコア計算を必要としない。著者らは複数のモデルとベンチマークで、DFlashおよびDSparkより1ステップあたりの受理トークン数が多く、高並列時の特定の64Kデータセットでは、ユーザーごとのデコード速度を揃えた条件でスループットが62%および81%高かったと報告している。

## 裏取り・注意点

- arXiv掲載の論文本文と投稿履歴を確認した。性能比較は著者らの実験報告であり、独立した再現確認ではない。報告された数値は対象モデル、ベンチマーク、並列度などの条件に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv:2611.34776](https://arxiv.org/abs/2611.34776)

## 変更履歴

- 2026-12-04: 初回登録

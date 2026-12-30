---
name: "ViDecide: Teaching Video Diffusion Models to Reason and Plan Step by Step"
genre: "article"
url: "https://arxiv.org/abs/2611.26389"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "投稿文にある推論時約30 GBのGPUメモリ要件は、確認した論文ページとプロジェクトページでは確認できない。成功率の数値は著者らが特定のベンチマーク条件で報告した結果であり、独立実測ではない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2125847026885881889"]
fetched_at: "2026-12-30T16:11:28.718244+00:00"
---

# ViDecide: Teaching Video Diffusion Models to Reason and Plan Step by Step

## テーマ

- 動画拡散モデルに、複数段階の視覚的な計画課題でルールに沿った状態遷移を生成させる ViDecide の研究論文。

## 著者の主張

- 論文と著者のプロジェクトページでは、過去の状態に条件づけて状態遷移を順次生成し、モデル自身が終了時点を決める方式、決定に重点を置く学習スケジュール、失敗した決定を成功した継続に対応づける Corrective Fine-tuning（CFT）が説明されている。著者らは、抽象ゲーム、計画課題、複数段階のロボット計画ベンチマークで平均 strict success rate 83.8%を報告し、標準 fine-tuning の23.3%、先行手法の67.8%と比較している。

## 裏取り・注意点

- arXivの論文要旨と著者プロジェクトページで手法と数値を確認した。プロジェクトページによると、strict success rate は目標到達に加えて全状態遷移でルールを守ったテスト動画の割合で、遷移をルール検証する。数値は著者らのベンチマーク報告であり、独立実測ではない。投稿文のGPUメモリ要件は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv）: https://arxiv.org/abs/2611.26389
著者プロジェクトページ: https://kevin-thu.github.io/ViDecide/

## 変更履歴

- 2026-12-30: 初回登録

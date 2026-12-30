---
name: "Coarse Semantic Blocks for Efficient Training-Free Sparse Attention"
genre: "article"
url: "https://arxiv.org/abs/2611.04313"
published: "2026-11-03"
flags: ["unverified"]
risk_notes: "速度・精度の数値は著者らがNVIDIA H200上で報告した実験結果で、独立した再現確認はしていない。記載されたモデル・ベンチマーク・設定以外での効果は不明。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/arnaudmercier/status/2138334409203855862"]
fetched_at: "2026-12-30T21:16:54.424445+00:00"
---

# Coarse Semantic Blocks for Efficient Training-Free Sparse Attention

## テーマ

- 長文脈LLMのattention計算を、追加学習なしで疎化する手法。プロンプト内のキーを位置によらず意味的なブロックにまとめ、各クエリが選んだブロックの元のキー・値にattentionする。

## 著者の主張

- 著者らは、各プロンプト・層・KV headごとにキーを球面k-meansでクラスタリングし、ブロックの重心をクエリごとに採点して選ぶ方法を提案している。prefillでは同じブロックを選んだクエリをまとめて処理し、decodeでは構築済みインデックスを使う。論文の実験では、Qwen3.5-4Bおよび35B-A3Bを単一のNVIDIA H200で評価し、インデックス構築を含めた速度やベンチマーク精度を報告している。これらは論文著者による報告値。

## 裏取り・注意点

- 論文本文に手法と実験設定の説明がある。主な設定では平均ブロックサイズ2,048、選択トークン予算は系列長の1/16。prefillのクラスタリングや実行方法には制約があり、論文ではプロンプト全体を先に利用する設定と、最初の64Kキーでクラスタを作る代替設定を説明している。実験結果の独立再現や、別のモデル・GPU・運用条件での性能は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文（v2）: https://arxiv.org/html/2611.04313v2

## 変更履歴

- 2026-12-30: 初回登録

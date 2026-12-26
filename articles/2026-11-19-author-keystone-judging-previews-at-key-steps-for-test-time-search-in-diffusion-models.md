---
name: "Keystone: Judging Previews at Key Steps for Test-Time Search in Diffusion Models"
genre: "article"
url: "https://arxiv.org/abs/2611.25530"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "性能値と有効性は論文著者の実験報告であり、独立した再現確認はしていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124246480336695620"]
fetched_at: "2026-12-26T15:46:48.790900+00:00"
---

# Keystone: Judging Previews at Key Steps for Test-Time Search in Diffusion Models

## テーマ

- Keystoneは、テキストから画像を生成する拡散・フローモデルの途中プレビューを評価し、最終画像まで生成する候補を選ぶテスト時探索手法。

## 著者の主張

- 論文では、プロンプトを物体・個数・色・位置に関する質問へ変換し、既製のマルチモーダル判定モデルで途中プレビューを採点すると説明している。著者らは、GenEvalとSD3.5-Mediumでの段階的pruningが、他の検証器によるbest-of-8より少ない生成計算量で高いスコアを得たと報告。投稿にある0.82、144回のネットワーク評価という比較値も著者らの実験条件での報告であり、一般的な性能保証ではない。

## 裏取り・注意点

- 論文本文は、途中プレビューを質問形式で採点し、複数の読み取りステップで候補を絞り、残った候補を最後まで生成する手順を記載している。著者らの実験報告を独立実測と混同しないこと。実用環境での再現性・有効性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（本文、要旨、公開日）：https://arxiv.org/abs/2611.25530

## 変更履歴

- 2026-12-26: 初回登録

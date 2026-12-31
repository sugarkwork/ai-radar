---
name: "MAGI-2: A 480B Frontier Video Generation Model"
genre: "video-gen"
url: "https://sand.ai/blog/magi-2/"
published: "2026-11-24"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2125899871169437920"]
fetched_at: "2026-12-31T09:52:15.015968+00:00"
---

# MAGI-2: A 480B Frontier Video Generation Model

## テーマ

- Sand.aiによるMAGI-2のモデル規模拡張、動画・音声の同時生成、Multi-Head Latent MoE、学習基盤、1080pアップスケーリングに関する技術記事。

## 著者の主張

- 著者は、MAGI-2を総パラメータ約480B・アクティブ約28B、事前学習データ約4T tokensのモデルと説明している。最大30秒・1080p・25fpsの音声付き動画生成、画像・動画・音声を合わせて最大20件の参照、タイムラインやショット制御、既存動画の編集に対応すると記載。Multi-Head Latent MoEではトークンを独立したヘッドに分け、ヘッド単位の静的な交換後にルーティングをローカル化する設計を説明している。また、参照画像をアップスケーリング段階に再投入する手法、Artificial Analysis Video Arena v2.1の4タスク平均EloがPreviewの998.5から1150.3になったという評価結果を報告。これらは記事の著者による説明・報告である。

## 裏取り・注意点

- 記事は2026-11-24公開のSand.ai公式研究記事。公式プロンプトガイドでも、価格US$0.08/秒、4〜30秒、1080p・25fps、画像10件・動画5件・音声5件までの参照条件を確認できる。記事は技術レポートとオープンソース公開を今後予定としており、記事本文だけでは重みの公開や独立した再現・性能検証は確認できない。著者自身も高速動作時の軌跡・連続性の乱れ、2Dアニメーションの細部動作、複雑な音響の表現などを改善課題として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Sand.ai公式研究記事「MAGI-2: A 480B Frontier Video Generation Model」および公式「MAGI-2 prompt guide」。

## 変更履歴

- 2026-12-31: 初回登録

---
name: "WorldLatent: A Unified 4D Latent Space for World Perception and Generation"
genre: "article"
url: "https://arxiv.org/abs/2611.31209"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "性能値や生成品質は論文著者による実験報告で、独立した再現確認ではない。確認した論文・プロジェクトページには重みや推論コードの配布案内を確認できなかった。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2125680673344348161"]
fetched_at: "2026-12-29T02:12:08.453054+00:00"
---

# WorldLatent: A Unified 4D Latent Space for World Perception and Generation

## テーマ

- WorldLatentは、RGB動画・深度・カメラレイを統合した4D潜在表現を使い、動画からの幾何・カメラ推定、テキストからの4D生成、深度とテキストによる外観編集を同じモデルで扱う研究フレームワーク。

## 著者の主張

- 著者らは、WorldVAEでRGB動画・深度・カメラレイを統合表現 z4d に圧縮し、凍結したWorldVAE上で単一の拡散モデルを学習させる構成を提示している。論文ではWorldLatent-14Bについて、17フレーム・512×512の出力例と、Sintel・Bonn RGB-D・ScanNetでのゼロショット評価、テキスト条件付き4D生成、深度条件付き編集を報告している。

## 裏取り・注意点

- arXiv論文本文とプロジェクトページで、モデル構成、出力例、評価データセットと著者報告の指標を確認。論文の表では、たとえばSintelの深度指標δ1は0.769、ScanNetのAbsRelは0.042と報告されている。これらは著者の実験結果であり、独立実測ではない。確認したページ上では重み・推論コードの公開先を確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2611.31209
論文本文: https://arxiv.org/html/2611.31209v1
プロジェクトページ: https://worldlatent.github.io/

## 変更履歴

- 2026-12-29: 初回登録

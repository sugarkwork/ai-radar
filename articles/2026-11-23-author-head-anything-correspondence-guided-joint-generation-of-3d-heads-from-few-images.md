---
name: "Head Anything: Correspondence-Guided Joint Generation of 3D Heads from Few Images"
genre: "article"
url: "https://kocasariumut.github.io/HeadAnything/"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "コードとモデルは論文で「will be released」と記載されている。今回確認した資料からは、一般利用できる配布状況や実用上の再現性を確認できない。論文の性能値は著者らの実験報告であり、独立実測ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/tokufxug/status/2125408531105075281"]
fetched_at: "2026-12-28T09:34:02.240062+00:00"
---

# Head Anything: Correspondence-Guided Joint Generation of 3D Heads from Few Images

## テーマ

- 少数の同一人物画像から、画像ごとの表情や視点に沿った詳細な3D頭部メッシュを共同生成する研究。

## 著者の主張

- 著者らは、事前学習済みの単一画像3D生成器を複数画像の共同denoisingに適応し、各3D tokenが他画像の対応点を参照するcorrespondence-attention adapterを導入したと説明している。対応点は生成器の単一画像出力にparametric head modelをfitして得るため、テスト時のground-truth scanは不要としている。論文ではhead scan評価で、比較対象の最良image-to-3D generatorに対しChamfer distanceを32%、フレーム間不整合を47%低減し、face trackingも改善したと報告している。これらは論文中の著者報告である。

## 裏取り・注意点

- プロジェクトページの手法説明と論文本文で、Pixal3Dを基盤にしたfine-tuning、DINOv3特徴による画像条件付け、複数画像の共同生成、FLAMEおよびMonoNPHM fitを用いた対応点構築を確認した。公開ページはコードとモデルへのリンクを掲げているが、論文本文ではコードとモデルを今後公開するとしており、利用可能性・実行条件・再現性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://kocasariumut.github.io/HeadAnything/
論文（arXiv）: https://arxiv.org/abs/2611.31143

## 変更履歴

- 2026-12-28: 初回登録

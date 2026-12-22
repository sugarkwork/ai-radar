---
name: "FineRich: Towards Holistic Fine-grained Text-rich Image Understanding via Versatile HTML-based Synthesis"
genre: "article"
url: "https://arxiv.org/abs/2612.11339"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "論文内の性能値は著者らの評価報告であり、独立した再現確認はない。投稿文のFRBench比較対象数「26」と論文要旨の「90組合せ」は異なる単位の記述で、arXiv要旨は評価モデル総数を示していないため、26モデルという投稿文の数字は論文要旨から確認できない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/xxxdemo9/status/2135200240307159383"]
fetched_at: "2026-12-22T03:42:57.976478+00:00"
---

# FineRich: Towards Holistic Fine-grained Text-rich Image Understanding via Versatile HTML-based Synthesis

## テーマ

- テキストの細部を含む画像（文書、図表など）を対象とした細粒度理解（TIU）の評価と学習手法を扱う研究論文。論文はFRBenchとHTMLベースの合成パイプライン、FineRichの二段階学習法を提案する。

## 著者の主張

- 著者らは、元画像をHTMLへ変換し、質問に関係する証拠領域の情報密度を高めて、出典を追跡できる注釈付きデータを作るパイプラインを説明している。この方法で34K件の訓練データを自動構築し、prefix-guided region-to-image OPSDによる細粒度文字認識の強化と、multi-task GRPOによる複数TIUタスクへの適応からなる二段階学習法FineRichを提案。著者らはFRBenchなどで有力な性能を得たと報告している。

## 裏取り・注意点

- 上記の手法と性能は論文に記載された著者らの説明・評価であり、独立実測としては確認していない。公開READMEにはFRBench評価コードのPython 3.11環境、依存関係の導入、予測JSONの形式、eval.pyの実行手順が記載されている。READMEは評価手順を示すもので、論文中の学習手法や性能を独立に検証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（2026-12-07提出）: https://arxiv.org/abs/2612.11339
公式プロジェクトREADME: https://github.com/inclusionAI/FineRich

## 変更履歴

- 2026-12-22: 初回登録

---
name: "SynthFun3D: Action-guided generation of 3D functionality segmentation data"
genre: "article"
url: "https://tev-fbk.github.io/synthfun3d/"
published: "2025-11-28"
flags: ["unverified"]
risk_notes: "性能値は著者らがページで報告した結果で、独立実測ではない。生成コードは公式READMEで「今後公開」とされており、現時点で手順の実用性・再現性は未確認。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138319212934283482"]
fetched_at: "2026-12-30T23:43:03.025678+00:00"
---

# SynthFun3D: Action-guided generation of 3D functionality segmentation data

## テーマ

- 行動を表す文章から、操作対象の機能部位を示すマスク付きの3Dシーン画像を生成し、3D機能理解タスクの学習データにする SynthFun3D の手法。

## 著者の主張

- 著者らの説明では、LLMで部屋のレイアウトと物体説明を作り、部位注釈付き3Dアセットを検索して、入力文の空間関係に沿って配置する。対象物と操作対象部位のマスクを取得し、対象周辺のランダムな軌道から複数視点をレンダリングして、素材の変更による拡張も行う。著者らは、実データだけで学習した場合と比べ、実データに合成データと拡張データを加えた評価で mAP +2.2、mAR +6.3、mIoU +5.7 と報告している。これらは著者の報告値。

## 裏取り・注意点

- 公式プロジェクトページと公式arXiv記録で、手法の概要と評価値を確認。公式GitHub READMEはウェブサイトのコードを含むリポジトリと説明し、手法のコードは今後公開予定としている。したがって、記事に記載された手法・評価の根拠は確認できるが、生成コードを用いた再実行や独立した効果検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://tev-fbk.github.io/synthfun3d/
公式arXiv記録（初回提出日・著者報告の評価値）: https://arxiv.org/abs/2511.23230
公式GitHub README（リポジトリ内容・コード公開状況）: https://github.com/tev-fbk/synthfun3d

## 変更履歴

- 2026-12-31: 初回登録

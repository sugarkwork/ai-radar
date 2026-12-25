---
name: "BrickFlow: Connectivity-Guided Brick Reconstruction"
genre: "3d-motion"
url: "https://kulits.github.io/BrickFlow/"
published: "2026-11-12"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123627397060948170"]
fetched_at: "2026-12-25T08:29:16.723466+00:00"
---

# BrickFlow: Connectivity-Guided Brick Reconstruction

## テーマ

- 既知のLEGO部品一覧と完成画像1枚から、各部品の3D位置・回転を推定する研究。公式ページでは時間スライダーでノイズ状態から組立候補への変化を確認できる。

## 著者の主張

- Peter Kulits、Cordelia Schmidは、手続き生成した組立データでSE(3)フローマッチングモデルを事前学習し、その1%の件数の画像付きデータで追加学習したと報告。推論時に解析的な接続場を使い、部品の接続位置を補正する。著者らはモデル規模、事前学習、接続誘導による組立品質の改善を報告している。

## 裏取り・注意点

- 公式論文では、部品形状にLDraw、接続関係にBrickNetの注釈を使用し、画像条件付き学習用のレンダリングにBlenderを使用すると説明。部品一覧は既知である必要があり、写真だけから部品の種類や個数を特定する手法ではない。遮蔽された内部構造には複数の解があり得る。改善効果は著者の評価結果で、独立実測は行っていない。公開日は同題の論文のarXiv初回投稿日。プロジェクトページ固有の公開日は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者公式プロジェクト https://kulits.github.io/BrickFlow/ ／ 論文 https://arxiv.org/abs/2611.17321 ／ 公式コードと実行例 https://github.com/kulits/BrickFlow ／ 重み https://huggingface.co/kulits/BrickFlow ／ データ https://huggingface.co/datasets/kulits/BrickFlow

## 変更履歴

- 2026-12-25: 初回登録

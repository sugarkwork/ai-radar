---
name: "FLiTo: Fast High-Fidelity 3D Generation via Image Supervision"
genre: "3d-motion"
url: "https://apple-aiml-research.github.io/ml-flito/"
published: "2026-12-17"
author: "Dorian Chan, Niki Nezakati, Muhammed Kocabas, Vishwanath Saragadam, Oncel Tuzel, Jen-Hao Rick Chang"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。論文の公開日にはarXivの初回投稿日を使用。プロジェクトページ自体の公開日は不明。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133963000038232459"]
fetched_at: "2026-12-23T11:09:54.059089+00:00"
---

# FLiTo: Fast High-Fidelity 3D Generation via Image Supervision

## テーマ

- FLiToは単一画像から3D Gaussianを生成する研究手法。LiToの潜在表現を1ステップで生成し、デコーダーで3D Gaussianやメッシュへ変換する。公式デモでは画像をアップロードし、SPZ・PLYの保存やSDFメッシュのGLB出力が可能。

## 著者の主張

- 著者は教師生成器との分布整合に加え、画像の特徴分布、意味的整合性、人間の選好に関する2D教師信号を利用したと説明する。論文では単一ステップの比較で最強のベースラインよりFIDが47%低いと報告。READMEの画像入力からGaussian生成までの平均時間はB200で0.2秒、M5 Maxで3.2秒。教師モデルは同Macで188秒と報告されている。著者は休憩室の写真7枚を使い、ClaudeがThree.jsで粗い部屋を作り、FLiToで各物体を生成した例を紹介している。

## 裏取り・注意点

- 公式READMEでは計測対象はObjaverseの50物体で、背景除去と保存を除外。論文の67.5ms・2.4秒はREADMEの0.2秒・3.2秒と異なるため、同じ計測値として扱わない。PBRメッシュは任意のプレビューで、複雑な形状では三角形がばらばらになる場合がある。人物・動物の生成品質は学習データの不足により一般物体より低いとREADMEにある。モデル、コード、第三者依存物はそれぞれのライセンスを確認する必要がある。既定の背景除去モデルは非商用限定。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ https://apple-aiml-research.github.io/ml-flito/ 、論文 https://arxiv.org/abs/2612.29504 、公式README https://github.com/apple-aiml-research/ml-flito 、モデル配布 https://huggingface.co/apple

## 変更履歴

- 2026-12-23: 初回登録

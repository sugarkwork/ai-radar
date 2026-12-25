---
name: "MVCHead: Multi-view Consistent 3D Gaussian Head Avatars “without” Multi-view Generation"
genre: "article"
url: "https://arxiv.org/abs/2605.25220"
published: "2026-05-24"
flags: ["unverified"]
risk_notes: "コード、重み、FaceGS-10Kデータセットは公式READMEで「Coming Soon」とされており、現時点で配布物の利用可能性は確認できません。論文の手法・評価値は著者の報告で、独立した実機検証ではありません。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133268421118988648"]
fetched_at: "2026-12-25T20:06:59.516117+00:00"
---

# MVCHead: Multi-view Consistent 3D Gaussian Head Avatars “without” Multi-view Generation

## テーマ

- 2D画像から3D Gaussian頭部アバターを一度のforward passで生成し、複数視点間の整合性をモデル内で扱うMVCHeadの研究。

## 著者の主張

- 著者らは、HiSSブロックでGaussianを粗から細へ段階的に精細化し、HiBiSSで複数方向の状態走査を行うと説明しています。SE(3) Multi-view Criticは自己レンダリング群が単一の3D構成に由来するかを判定し、実際の複数視点ペアなしで視点間整合性を学習する設計です。論文とプロジェクトページでは、各アバターを約240K Gaussianで表し、MEt3Rなどの比較結果も報告しています。これらの性能・品質の記述は著者らの報告です。

## 裏取り・注意点

- arXiv掲載の論文要旨と公式プロジェクトページで手法の説明を確認しました。論文はCVPR 2026掲載と記載されています。公式GitHub READMEではコード、重み、FaceGS-10Kデータセットが「Coming Soon」と記されており、利用可能な配布物や実行手順は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv 論文ページ](https://arxiv.org/abs/2605.25220) · [著者らのプロジェクトページ](https://humansensinglab.github.io/MVCHead/) · [公式GitHub README](https://github.com/humansensinglab/MVCHead/blob/main/README.md)

## 変更履歴

- 2026-12-25: 初回登録

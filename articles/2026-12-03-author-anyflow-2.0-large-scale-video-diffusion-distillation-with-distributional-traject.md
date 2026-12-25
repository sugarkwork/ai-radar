---
name: "AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression"
genre: "article"
url: "https://nvlabs.github.io/AnyFlow/2.0/"
published: "2026-12-03"
flags: ["unverified"]
risk_notes: "性能比較と効果は著者らの実験報告。独立した再現・実測は確認していない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2136371228302770530"]
fetched_at: "2026-12-25T20:19:27.971368+00:00"
---

# AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression

## テーマ

- AnyFlow 2.0の拡散モデル蒸留手法「Distributional Trajectory Regression (DTR)」を紹介する研究プロジェクトページ。テキストからの画像・動画・音声付き動画生成モデルなどを対象にした手法を扱う。

## 著者の主張

- 著者らは、学生モデルの同じオンポリシー中間状態に軌道の速度回帰と分布マッチングを適用することで、教師モデルの動態を保ちながら状態分布のずれを補正すると説明している。また、連続的にパラメータ化したfake-scoreと局所的な再ノイズ付加を使い、fake-score推定での分布混合を抑えるとしている。著者らの実験では、画像・動画・音声付き動画の蒸留、および動画世界モデルやストリーミング生成レンダリングへの拡張で比較手法を上回ったと報告している。

## 裏取り・注意点

- プロジェクトページとリンク先arXiv論文の要旨・図解を確認。DTRの手法説明と比較結果は論文著者らによる記述であり、独立検証済みの効果ではない。掲載ページ自体が手法の一次資料として利用できる。実用性や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIA AnyFlow 2.0プロジェクトページ: https://nvlabs.github.io/AnyFlow/2.0/
arXiv論文・公開日: https://arxiv.org/abs/2612.05524

## 変更履歴

- 2026-12-25: 初回登録

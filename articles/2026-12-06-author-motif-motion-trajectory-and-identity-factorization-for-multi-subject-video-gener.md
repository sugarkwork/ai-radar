---
name: "MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.10066"
published: "2026-12-06"
flags: ["unverified"]
risk_notes: "論文に記載された手法・評価結果であり、利用者による実用性や再現性の独立確認は未確認（unverified）。評価値は著者らの実験条件に基づく報告。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131781123709505887"]
fetched_at: "2026-12-27T08:34:28.927117+00:00"
---

# MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation

## テーマ

- MoTIFは、複数人物の動画生成で、人物の外見（identity）、画面内の位置（trajectory）、身体動作（motion）を個別に指定する研究フレームワーク。動作参照の画角や位置と、生成先の人物・軌跡を切り離すことを目指す。

## 著者の主張

- 論文では、人物ごとに外見画像、各フレームの2Dバウンディングボックス、正規化した身体ポーズ列を条件として与える。ポーズ列はカメラ・シーン情報や人物の位置を除いた、人物中心の3D関節表現を2Dスケルトン動画にしたもの。時間軸上で複数の動作動画、単一フレームのポーズ、動作制御のない区間を組み合わせられると説明している。著者らは複数人物の時間的合成実験で、最良ベースラインに対しpose errorを17%低減し、identity accuracyが2.5倍になったと報告している。

## 裏取り・注意点

- 論文本文が手法と評価結果の出典。記載された仕組みは、動画から人物マスクを抽出し、外見画像・2Dボックス・正規化した身体ポーズを作り、人物ごとの対応を保って動画生成モデルに入力するもの。評価値は著者らによる実験報告で、独立実測ではない。実用・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび本文（arXiv:2612.10066v1）。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Comet: Growing Full-Body Motion from Egocentric Observations"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.25656"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/jiefengli_jeff/status/2133717836510208333"]
fetched_at: "2026-12-24T20:48:22.669254+00:00"
---

# Comet: Growing Full-Body Motion from Egocentric Observations

## テーマ

- ヘッドマウントカメラなどのエゴセントリック観測から、観測がまばらな手や身体の情報を使って着用者の全身動作を再構成する研究。

## 著者の主張

- 論文ではCometを、エゴセントリック全身再構成を生成的モーション・インペインティングとして扱うモーション拡散モデルと説明する。カメラ軌跡、3D手首観測、可視身体部位の2Dキーポイントを条件にし、観測ごとのノイズ水準を使って信頼性の低い検出を補正する。著者らは、動作精度と品質で既存手法を上回り、人体とヒューマノイドの骨格向け動作注釈に利用できると報告している。

## 裏取り・注意点

- 論文本文とNVIDIAの公式プロジェクトページで題名、手法の概要、人体・ヒューマノイドへの適用を確認。Unitree G1への適用を含むが、公式ページではコードは「coming soon」とされており、利用可能な配布物や独立した実機検証は確認できていない。性能比較は著者らの論文内評価として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文（一次資料）: https://arxiv.org/abs/2612.25656
NVIDIA公式プロジェクトページ: https://research.nvidia.com/labs/dair/comet/

## 変更履歴

- 2026-12-24: 初回登録

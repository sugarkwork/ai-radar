---
name: "Comet: Growing Full-Body Motion from Egocentric Observations"
genre: "3d-motion"
url: "https://research.nvidia.com/labs/dair/comet/"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "プロジェクトページではコードが「coming soon」とされており、利用可能な実装や再現手順は確認できていない。論文記載の評価結果は著者らの報告であり、独立実測ではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/jiefengli_jeff/status/2133717836510208333"]
fetched_at: "2026-12-24T20:48:34.632336+00:00"
---

# Comet: Growing Full-Body Motion from Egocentric Observations

## テーマ

- 頭部装着カメラの映像から、人間やヒューマノイドの全身3D動作を復元するCometの研究紹介。

## 著者の主張

- 著者らは、カメラ軌跡をルート動作として使い、3D手首観測と、見えている身体部位の2Dキーポイントをカメラ基準のray-depth表現に対応させると説明している。観測済みの特徴を拡散生成の各段階で入力へ書き込むmasked conditioningを採用し、観測の信頼度に応じたノイズレベルも設定する。論文では、モーションキャプチャ由来のベンチマークおよび実映像ベンチマークで既存手法と比較した結果を報告し、人間とヒューマノイドの骨格への適用例を示している。これらは論文中の著者らの説明・評価報告である。

## 裏取り・注意点

- NVIDIA公式ページで著者所属、プロジェクト概要、論文・補足資料へのリンクを確認。論文には入力観測の表現、観測特徴のimputation、ノイズを含む観測への条件付けなどの手法が記載されている。公式ページのコード欄は「coming soon」で、記事から実装を取得して再現できるかは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIA Research公式プロジェクトページ：https://research.nvidia.com/labs/dair/comet/
論文：https://research.nvidia.com/labs/dair/comet/static/pdf/comet.pdf
arXiv公開日確認：https://arxiv.org/abs/2612.25656

## 変更履歴

- 2026-12-24: 初回登録

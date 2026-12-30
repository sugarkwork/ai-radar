---
name: "Animus3D: Motion Score Distillationによるテキスト駆動3Dアニメーション"
genre: "3d-motion"
url: "https://qiisun.github.io/animus3d_page/"
published: "2025-12-15"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2138107835649036786"]
fetched_at: "2026-12-30T16:01:13.134962+00:00"
---

# Animus3D: Motion Score Distillationによるテキスト駆動3Dアニメーション

## テーマ

- 静的な3Dオブジェクトと動きのテキスト記述から、時系列の3Dアニメーションを生成するAnimus3Dの研究手法。

## 著者の主張

- 著者らは、canonicalな3D Gaussianの各時刻の属性変化をmotion fieldで表現し、動画拡散モデルとLoRA適応モデルの予測を使うMotion Score Distillationを提案している。時間・空間正則化で変形の乱れを抑え、motion refinement moduleで時間解像度と細かな動きを拡張すると説明。品質や既存手法との比較優位は著者らの論文内の報告。

## 裏取り・注意点

- プロジェクトページと論文本文で手法の構成・出力例を確認。公式GitHub READMEは実装を今後収録すると記載しており、確認時点で利用可能な実装・再現手順は確認できない。ここに記載した手法説明は著者資料に基づくもので、独立した実機検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者プロジェクトページ: https://qiisun.github.io/animus3d_page/
論文PDF: https://qiisun.github.io/animus3d_page/static/main.pdf
公式GitHub README: https://github.com/qiisun/animus3d/blob/main/README.md

## 変更履歴

- 2026-12-30: 初回登録

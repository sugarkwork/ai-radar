---
name: "SC-GS: Sparse-Controlled Gaussian Splatting for Editable Dynamic Scenes"
genre: "3d-motion"
url: "https://yihua7.github.io/SC-GS-web/"
published: "2023-12-04"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2134219692285780345"]
fetched_at: "2026-12-22T09:41:24.972421+00:00"
---

# SC-GS: Sparse-Controlled Gaussian Splatting for Editable Dynamic Scenes

## テーマ

- 単眼の動的動画から3D Gaussian Splattingでシーンを再構成し、疎な制御点を操作して動きを編集するSC-GSの研究プロジェクト記事。

## 著者の主張

- 著者らは、密な3D Gaussiansで外観を表し、より少数の制御点と変形MLPで時間依存の6 DoF変換をモデル化すると説明している。制御点の変換を近傍Gaussiansへ補間し、適応的な制御点調整と局所剛性を促すARAP損失を用いる。記事は、学習済み制御点グラフを変形してシーンの動きを編集できるとしている。これらは著者による手法・効果の説明であり、独立した実測結果としては扱わない。

## 裏取り・注意点

- 公式プロジェクトページと論文で、単眼動画からの動的シーン再構成、疎な制御点、時間依存変換、Gaussiansへの補間、局所剛性の考え方を確認した。公式リポジトリREADMEには学習・編集コードがあり、2025-06-19の更新として静的Gaussian .ply編集の追加も記載されている。投稿本文にあるGUI操作や複数ポーズの補間・カメラ経路の詳細は、プロジェクトページ本文だけでは確認できていない。実用・再現性の独立確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [SC-GSプロジェクトページ](https://yihua7.github.io/SC-GS-web/) · [arXiv論文・投稿履歴](https://arxiv.org/abs/2312.14937) · [公式リポジトリREADME](https://github.com/CVMI-Lab/SC-GS)

## 変更履歴

- 2026-12-22: 初回登録

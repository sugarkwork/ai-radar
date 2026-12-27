---
name: "FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.15683"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "論文が報告する全データセットの規模は43.6時間・5,325エピソードだが、確認した公開プレビューは開発中で、投稿文では4,135エピソード・約29.1時間とされている。公開プレビューの範囲と論文記載の全体規模を区別すること。精度や下流タスクの改善は論文著者の報告であり、独立検証は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131320589986230488"]
fetched_at: "2026-12-27T19:14:20.623176+00:00"
---

# FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions

## テーマ

- FORM-HOIは、人と物体の相互作用を記録した多視点ステレオ映像から、全身動作と物体のメートル座標系6自由度軌跡を推定するデータセットおよびパイプラインを扱う研究。論文は43.6時間、50人、96物体を報告している。

## 著者の主張

- 著者らは、マーカーやウェアラブルセンサーなしで収録し、各視点の推定結果を統合して人と物体の軌跡を得る手法を説明している。自動チェックと人による確認で失敗区間をフラグ付けするが、推定姿勢自体は修正しないという。マーカー式モーションキャプチャとの比較でセンチメートル級精度を報告し、再構成・予測・シミュレーション内のヒューマノイド方策学習でデータ利用による改善を報告している。これらは論文著者の報告である。

## 裏取り・注意点

- 論文の一次資料とNVIDIAのプロジェクトページを確認。プロジェクトページは、4台のステレオカメラ、SAM3D-Bodyによる人体推定、FoundationStereoの深度とFoundationPoseによる物体追跡、品質確認の概要を説明している。Hugging Faceの配布ページにはCC BY 4.0と開発中の表示がある。公開プレビューの規模は論文の全体規模と異なるため、利用可能なデータ量は配布ページの現状を基準に確認すること。実機や独立環境での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv）: https://arxiv.org/abs/2612.15683
NVIDIAプロジェクトページ: https://nvidia-isaac.github.io/FORM-HOI/
公開データセットプレビュー: https://huggingface.co/datasets/nvidia/form-hoi

## 変更履歴

- 2026-12-27: 初回登録

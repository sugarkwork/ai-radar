---
name: "AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim"
genre: "article"
url: "https://kevinxu02.github.io/real2sim-indoor-site/aha3d/"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "所要時間やベンチマーク結果はプロジェクト作者の説明・報告であり、独立した再現確認ではない。リポジトリREADMEでは約30分のMinimum Modeと約1～1.5時間の高精度構成が案内されているが、これらも作者側の目安。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134914269376549298"]
fetched_at: "2026-12-21T19:47:07.436743+00:00"
---

# AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim

## テーマ

- 写真または動画から編集可能なBlenderの室内シーンを作り、入力画像とレンダーの差をもとに形状・配置・照明・素材を段階的に改善するAHa-3Dの方法。

## 著者の主張

- 記事では、コードが物体や画像領域の優先順位付け、確認に適したフレームの選択、X-Ray表示、ポーズや照明出力の数値最適化を行い、エージェントが修正判断をする構成を説明している。著者らはHARMONY300でChamfer Distanceが従来比較手法より20%低く、フォトメトリック損失が約半分になったと報告している。これらは著者の実験報告であり、独立実測として扱わない。

## 裏取り・注意点

- 公開リポジトリのREADMEにも、入力準備、ジオメトリ改善、外観改善、任意のブラウザー出力の流れと、Minimum Mode約30分・高精度構成約1～1.5時間という作者側の目安が記載されている。論文向けの再現にはREADMEが指定する凍結版v1.0を使う案内がある。記事の手法・結果や実行時間は独立に再現確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者のプロジェクト記事: https://kevinxu02.github.io/real2sim-indoor-site/aha3d/
著者らの論文（公開日と手法・結果の照合）: https://arxiv.org/abs/2612.15487
公式リポジトリREADME（実行手順・所要時間目安・凍結版の案内）: https://github.com/KevinXu02/aha-3d

## 変更履歴

- 2026-12-22: 初回登録

---
name: "ASU Open Sources Open4DGS for Genlock-Free 4D Gaussian Splatting"
genre: "article"
url: "https://radiancefields.com/asu-open-sources-open4dgs-for-genlock-free-4d-gaussian-splatting"
published: "2026-11-18"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2123225409496158608"]
fetched_at: "2026-12-24T11:31:08.679358+00:00"
---

# ASU Open Sources Open4DGS for Genlock-Free 4D Gaussian Splatting

## テーマ

- Arizona State UniversityのNarrative and Emerging Media Programが公開したOpen4DGSを紹介する記事。ハードウェア同期（genlock）なしの複数カメラ映像から4D Gaussian Splattingを構築するパイプラインを扱う。

## 著者の主張

- 記事によると、処理は映像のフレーム抽出・時刻合わせ、COLMAPによるカメラ校正、前景マスク生成、カメラ間のサブフレーム同期とローリングシャッター読出し時間の推定、RoMa v2とMEMFOFによる対応点追跡、TRiGSベースの学習、出力の順に進む。高速移動点には1フレームのサブキーフレームを追加し、長い撮影は時間チャンクに分割する。出力は.trigsbinタイムラインおよびフレームごとのPLYで、Blender、Unreal Engine、WebGL向けと説明されている。学習中に再構成を確認するビューアも紹介される。

## 裏取り・注意点

- 公式Open4DGSプロジェクトページには、同期solverの式と実行例、7段階のワークフロー、学習・ビューアのコマンド例、PLY出力の説明が掲載されている。公式ページはサンプル結果や性能値も掲載しているが、ここでは独立した再現・実機検証結果として扱わない。記事は技術概要であり、完全な実行手順や全環境での動作を保証するものではない。記事の技術説明は未検証で、実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://radiancefields.com/asu-open-sources-open4dgs-for-genlock-free-4d-gaussian-splatting
公式プロジェクトページ（手順・技術記述）: https://open4dgs.asunemlabs.com/

## 変更履歴

- 2026-12-24: 初回登録

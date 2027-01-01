---
name: "Horizon4D: Scaling Text-Driven 4D Mesh Generation with Compact Trajectory Voxel Latents"
genre: "3d-motion"
url: "https://arxiv.org/html/2612.47492v1"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "論文の著者らは手法と実験結果を報告しているが、独立した実機検証ではない。プロジェクトページではコードが「Coming Soon」とされており、利用者が手順を再現できるかは未確認。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2138726636124049905"]
fetched_at: "2027-01-01T06:42:06.303970+00:00"
---

# Horizon4D: Scaling Text-Driven 4D Mesh Generation with Compact Trajectory Voxel Latents

## テーマ

- 静的な3Dメッシュを入力とし、テキスト指示から固定トポロジーの4Dメッシュアニメーションを生成するHorizon4Dの研究論文。

## 著者の主張

- 論文では、Trajectory Voxels（T-Voxels）が空間位置とメッシュの連結成分を組み合わせて動きを表現し、同じボクセル内で接触する別々の面にも個別の軌跡を割り当てると説明している。空間方向は各軸16分の1に圧縮し、16フレームを特徴チャネルへまとめる構成で、連続するテキスト指示による長尺生成を扱う。著者らは最大256フレームの実験と、1,628時間・約115,000オブジェクトからなるHorizon-1600hデータセットを報告している。これらは論文中の著者報告である。

## 裏取り・注意点

- 論文本文にはT-Voxel表現、圧縮、長尺生成の処理と実験設定が記載されている。プロジェクトページにはインタラクティブビューアと結果への導線があり、コードは「Coming Soon」と表示されている。独立した再現実験や実用時の性能は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv HTML版）: https://arxiv.org/html/2612.47492v1
著者のプロジェクトページ: https://jinzhangyu.github.io/projects/Horizon4D/

## 変更履歴

- 2027-01-01: 初回登録

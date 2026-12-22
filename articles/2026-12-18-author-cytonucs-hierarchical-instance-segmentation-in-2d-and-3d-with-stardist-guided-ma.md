---
name: "CytoNucs: Hierarchical Instance Segmentation in 2D and 3D with StarDist-Guided Mask Refinement"
genre: "article"
url: "https://www.biorxiv.org/content/10.64898/2026.12.11.771006v1"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。性能は著者の報告であり、独立検証結果ではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tokufxug/status/2134829398411084138"]
fetched_at: "2026-12-21T10:46:46.856627+00:00"
---

# CytoNucs: Hierarchical Instance Segmentation in 2D and 3D with StarDist-Guided Mask Refinement

## テーマ

- 2D画像と3D体積画像で、細胞や核を個別に分割し、親子関係を対応付ける手法。核数や核と細胞全体の面積比の測定に利用できると著者は説明する。

## 著者の主張

- StarDistで候補を検出し、候補に応じてマスクを精緻化する。著者は顕微鏡画像の評価で核と細胞の組の再現率が比較対象と同等以上だったと報告する。一方、多核細胞は難しく、腹部CTの腎腫瘤分割ではnnU-Netがより高精度だったとしている。

## 裏取り・注意点

- 対応READMEに手法、推論方法、依存関係が記載されている。Dockerによる例はLinux、NVIDIA GPU、NVIDIA Container Toolkitを前提とする。Python環境は3.10を案内し、CPU推論は低速と説明する。論文本文の直接取得はできず、著者の要旨とREADMEで確認した。実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文：https://www.biorxiv.org/content/10.64898/2026.12.11.771006v1
公開日一覧：https://connect.biorxiv.org/archive/show_cat
著者のREADME：https://github.com/podtyazhki1337/Cyto-Nucs-Stardist-2D-3D

## 変更履歴

- 2026-12-22: 初回登録

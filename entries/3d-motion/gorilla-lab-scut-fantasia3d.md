---
name: "Fantasia3D"
genre: "3d-motion"
url: "https://github.com/Gorilla-Lab-SCUT/Fantasia3D"
repo: "Gorilla-Lab-SCUT/Fantasia3D"
license: "Apache-2.0"
stars: 776
language: "Python"
created: "2023-03-27"
updated: "2024-05-29"
forks: 44
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 163246
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134317844577870316"]
fetched_at: "2026-12-21T18:03:25.500228+00:00"
---

# Fantasia3D

## 出来ること

- 形状と外観を分けて最適化するText-to-3D手法。READMEによると、形状生成ではDMTetの変形可能な四面体格子から最適化中に三角形メッシュを抽出し、法線画像やマスク画像を使って拡散モデルに形状を誘導する。外観生成ではBRDF材質表現を利用すると説明されている。

## 目的・背景

- READMEは、形状と外観では問題の性質が異なるとして、生成過程を分離する動機を説明している。形状の表面表現と外観のBRDF物理事前情報を利用する設計として紹介されている。

## 依存関係

- 添付されたREADME本文から、必要な依存関係の一覧は確認できない。

## 実行条件

- READMEによると、公式設定は通常8 GPUで使われる。少ないGPU数では全体バッチサイズが小さくなり、同じ結果を再現できない場合があると作者は説明し、設定でバッチサイズを増やす方法を挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEで確認できた範囲では、形状最適化にDMTetを用い、初期段階では法線とマスクを連結した64×64×4画像、後期段階では512×512×3の法線画像を使う構成が説明されている。少ないGPU数で公式設定の結果を再現しにくい場合、設定ファイルのバッチサイズを手動で増やす方法が示されている。

## 変更履歴

- 2026-12-22: 初回登録

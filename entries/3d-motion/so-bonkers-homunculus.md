---
name: "Homunculus"
genre: "3d-motion"
url: "https://github.com/So-bonkers/Homunculus"
flags: ["unverified"]
risk_notes: "READMEはv2.0を記載。UltraTexで使用するFLUX.2 Kleinのベースモデルは非商用ライセンスとされる。各外部モデルの利用条件と必要なGPUメモリの詳細は添付範囲では未確認。"
repo: "So-bonkers/Homunculus"
stars: 0
forks: 0
open_issues: 1
size_kb: 53572
language: "Python"
created: "2026-10-06"
updated: "2026-11-16"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133426970679468125"]
fetched_at: "2026-12-25T07:33:20.383296+00:00"
---

# Homunculus

## 出来ること

- キャラクター画像、正面・左・背面・右の4面図、またはSTL・OBJ・PLY・GLB・FBXの3Dモデルを入力できる。READMEによると、52ボーンのMixamo形式の骨格とスキンウェイトを付与し、動画やテキストから動作を設定する。指のポーズ編集、部分的な形状修復、再テクスチャにも対応する。

## 目的・背景

- 画像から形状、色、リグ、アニメーションを段階的に作成する制作工程をまとめたアプリ。作者は単独・複数のダンサーの動作転写例を掲載している。手の自動ラベルは作者のテストで人手ラベルとの一致率が約30〜42%とされ、下書きとして扱うよう説明されている。

## 依存関係

- READMEの工程表ではPixal3Dが形状生成、Blenderが色投影とベイク、Make-It-Animatableがリグ生成、GVHMRが動画動作推定、UniMateがテキストからの動作生成を担う。UltraTexはFLUX.2 Klein base 9BとLoRAをComfyUIで使用する。

## 実行条件

- 作者は24 GB GPU 1枚でローカル実行できると説明している。レビュー工程はローカルモデル、人手、またはレビューなしを選択できる。OS、GPU機種、各依存パッケージのバージョンは添付READMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEではローカルWebアプリから画像またはモデルを入力し、各工程を確認してリグ生成とアニメーションを進める。動画から動作を転写するCLI例は `--anim-video clip.mp4 --anim-from 30 --anim-to 50`。インストールコマンドは添付範囲に記載されていない。

## 変更履歴

- 2026-12-25: 初回登録

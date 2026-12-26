---
name: "Vitrine"
genre: "other"
url: "https://github.com/DreamLab-AI/Vitrine"
repo: "DreamLab-AI/Vitrine"
stars: 2
forks: 3
open_issues: 1
size_kb: 641173
language: "C++"
created: "2026-06-25"
updated: "2026-10-22"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136741308580700357"]
fetched_at: "2026-12-26T21:03:03.443062+00:00"
---

# Vitrine

## 出来ること

- READMEの説明では、部屋や室内物品の写真・動画から、Unreal Engine 5.8向けのシーンを生成する。部屋はGaussian splatまたはポリゴンメッシュ、物品は個別に再構成したテクスチャ付きメッシュとして扱う。処理経路は撮影状態に応じて選ぶ構成とされている。

## 目的・背景

- 文化遺産のデジタル化を想定した、撮影データからゲームエンジン向けシーンまでのパイプラインとして説明されている。READMEは、ぼけ、撮影範囲の不足、深度データの有無などに応じて再構成経路を切り替える設計を掲げている。

## 依存関係

- READMEに挙がる構成要素は、COLMAP、LichtFeld Studio、SAM3、TRELLIS.2、Unreal Engine 5.8など。オブジェクト再構成にはHunyuan3D-2.1やSAM3D、メッシュ生成にはTSDFやCoMe/MILoなどの経路も記載されている。全依存関係や各構成の必須・任意の区別は、README抜粋だけでは確定できない。

## 実行条件

- READMEは単一のオンプレミスDockerイメージを掲げ、GPUコンテナ構成としてGPU 0・GPU 1の用途を記載している。Unreal Engine 5.8はオプションのoverlayとして説明されている。具体的な最低GPU要件や対応OSは、確認したREADME記述からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの概要に沿った流れは、部屋の写真または動画を入力し、フレーム品質・カバレッジ・深度などを診断して経路を選び、COLMAPでカメラ構造を推定すること。部屋はGaussian splatまたはメッシュとして処理し、物品はSAM3で切り出してTRELLIS.2などでメッシュ化し、Unreal Engine 5.8向けに出力する。これはREADME記載の概要手順であり、ここでは実行を検証していない。

## 変更履歴

- 2026-12-26: 初回登録

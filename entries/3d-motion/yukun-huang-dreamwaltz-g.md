---
name: "DreamWaltz-G"
genre: "3d-motion"
url: "https://github.com/Yukun-Huang/DreamWaltz-G"
repo: "Yukun-Huang/DreamWaltz-G"
license: "unknown"
stars: 158
language: "Python"
created: "2024-09-13"
updated: "2025-07-10"
forks: 10
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 78430
archived: false
flags: ["unverified"]
risk_notes: "README本文の取得内容は推論節の途中で終わっており、以降の手順は確認できない。SMPL-X、FLAME、VPoser等のモデル準備が必要で、モデルの利用条件はREADMEだけでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133857301866094824"]
fetched_at: "2026-12-24T06:18:20.523348+00:00"
---

# DreamWaltz-G

## 出来ること

- READMEは、テキストからの3Dアバター作成、表情を含む全身アニメーション、形状の制御・編集、2D人物動画の再演、3D Gaussianシーン合成を用途として説明している。配布済みの12体の全身3D Gaussianアバターは学習なしの推論に利用できると記載されている。表情制御はw_exprのアバターが対応し、wo_exprは非対応とREADMEにある。

## 目的・背景

- READMEによると、本手法はハイブリッドな3D Gaussianアバター表現と骨格誘導の2D拡散を用いる学習フレームワーク。学習データは不要と説明されている。

## 依存関係

- READMEのセットアップでは提供スクリプトによる依存パッケージ導入とconda環境dreamwaltzの有効化を案内している。学習・推論にはSMPL-X、FLAME、VPoserの人間テンプレートモデルが必要。CUDA拡張はInstant-NGP向けに実行時ビルドされると説明され、手動ビルドコマンドも掲載されている。

## 実行条件

- READMEは学習全体について、単一のNVIDIA L40S GPUで数時間と記載している。事前学習済みアバターを配置すれば推論に利用できる。必要なテンプレートモデルや事前学習済みファイルの入手・配置手順もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのセットアップ手順は、リポジトリをcloneし、`bash scripts/install.sh`を実行して依存関係を導入し、`conda activate dreamwaltz`で環境を有効化する流れ。表情制御ありの学習例は`bash scripts/train_w_expr.sh "a chef dressed in white"`、表情制御なしの例は`bash scripts/train_wo_expr.sh "Rapunzel in Tangled"`。推論の詳細手順は取得したREADME本文が途中で終わるため確認できない。

## 変更履歴

- 2026-12-24: 初回登録

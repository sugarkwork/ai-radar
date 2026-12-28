---
name: "3DAnimals"
genre: "3d-motion"
url: "https://github.com/3DAnimals/3DAnimals"
repo: "3DAnimals/3DAnimals"
license: "MIT"
stars: 151
language: "Python"
created: "2024-07-25"
updated: "2025-10-12"
forks: 19
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 474
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能は掲載情報に基づくもので、実環境での動作や再現性は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2137269786635559093"]
fetched_at: "2026-12-28T05:33:41.029178+00:00"
---

# 3DAnimals

## 出来ること

- MagicPonyは単一画像から特定種の動物を、3D-Faunaは四足動物を対象に、関節付き3D形状として再構成するモデル。Ponymationは動物種の関節付き3Dモーションを生成するモデル。READMEは、推論時にRGB画像を使用し、既定のテスト設定で再構成ビューと3Dメッシュを保存できると説明している。

## 目的・背景

- 動物の単一画像3D再構成と動作生成に関するMagicPony、3D-Fauna、Ponymationのコードを統合し、設定ファイルを指定する共通の実行入口を提供する。各プロジェクトは個別の設定、データセット、事前学習済みモデルを使う。

## 依存関係

- READMEではインストール手順をINSTALL.mdに案内している。依存パッケージの詳細は添付README本文にない。

## 実行条件

- README記載の基本形は、データを準備した後に `python run.py --config-name CONFIG_NAME` を実行する方法。複数GPUでの学習には `accelerate launch --multi_gpu run.py --config-name CONFIG_NAME` を案内している。GPU等の具体的な必要条件は本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. INSTALL.mdの手順に従って環境を準備する。2. `data/` 配下のスクリプトで対象プロジェクトのデータセットを取得し、必要なら `results/` 配下のスクリプトで事前学習済みモデルを取得する。3. `configs/` の `test_*` 設定で入力画像のパスを確認し、`python run.py --config-name CONFIG_NAME` を実行する。READMEによると、テストではRGB画像が必要で、既定設定は再構成ビューと3Dメッシュを保存する。

## 変更履歴

- 2026-12-28: 初回登録

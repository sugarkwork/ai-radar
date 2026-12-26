---
name: "ArcheOne-3D"
genre: "other"
url: "https://github.com/ArcheOne-AI/ArcheOne-3D"
repo: "ArcheOne-AI/ArcheOne-3D"
license: "Apache-2.0"
stars: 277
language: "Python"
created: "2026-12-13"
updated: "2026-12-14"
forks: 11
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 82999
archived: false
flags: ["unverified"]
risk_notes: "READMEの提供内容は推論例の途中で切れているため、全依存関係や実行条件は確認できない。自然言語の対応範囲と日本語対応もREADME記載からは不明。ベンチマーク性能はREADMEに記載された著者側の評価結果で、独立実測ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132830541569458286"]
fetched_at: "2026-12-26T08:47:51.776830+00:00"
---

# ArcheOne-3D

## 出来ること

- 画像と自然言語指示などの入力から、指定された物体の3Dバウンディングボックスを出力する。入力にはカテゴリラベル、2D点、矩形のプロンプトも使えるとREADMEに記載。深度入力は任意。出力は対象ごとのJSON配列で、カメラ座標系の中心位置と寸法はメートル単位、角度はπで正規化される。

## 目的・背景

- 実環境のシーンから指示に対応する物体を3Dで位置特定する研究プロジェクト。READMEでは大規模な指示付きデータセットを基盤とし、深度入力による検出精度の向上を説明している。掲載された性能比較は著者側の評価として扱う。

## 依存関係

- READMEのインストール手順にはPython 3.12、SAM2、lingbot-depth、Conda環境、setup_env.shが記載されている。チェックポイント取得例にはQwen3.5-4B、SAM2.1 Hiera Large、lingbot-depth、ArcheOne-3Dが挙げられている。全依存関係は提供されたREADME抜粋から確認できない。

## 実行条件

- READMEに記載の環境作成例はCondaでPython 3.12を使う。推論例はscripts/inference.pyから実行し、RGBのみの例と深度を使う例がある。深度値の単位はミリメートルと記載。OS、必要なGPUやメモリなどの条件は提供されたREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリを取得し、thirdpartyにSAM2とlingbot-depthを取得してConda環境を作成後、bash setup_env.shを実行し、source model_setting.shを読み込む。チェックポイントを準備してから、例として `python scripts/inference.py --type 3 --prompt "the red mug on the table" --image path/to/scene.jpg` を実行する。

## 変更履歴

- 2026-12-26: 初回登録

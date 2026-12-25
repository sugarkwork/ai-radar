---
name: "AnyGarment"
genre: "3d-motion"
url: "https://github.com/dumoulina/anygarment"
flags: ["unverified"]
risk_notes: "衣服の変形予測や新しい形状・素材への対応はREADMEおよび論文題名に示された開発者側の説明です。独立した実機検証は未確認です。 GitHub APIでライセンスを確認できていません。"
repo: "dumoulina/anygarment"
stars: 0
forks: 0
open_issues: 0
size_kb: 48577
language: "JavaScript"
created: "2026-12-04"
updated: "2026-12-15"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133238226672554122"]
fetched_at: "2026-12-25T20:13:34.337935+00:00"
---

# AnyGarment

## 出来ること

- 開発者の説明では、UVパラメータ付きの衣服テンプレートから動的な衣服を生成します。READMEにはサンプルデータを使う実行例があります。

## 目的・背景

- READMEは、任意の3D衣服を対象とするUV Diffusion Transformerによる物理ベースの衣服ダイナミクスを掲げています。新しいカットや素材への対応などの性能は、開発者側の主張として扱います。

## 依存関係

- READMEの手順はconda環境ファイルを使います。人体モデルとしてSMPLHが必要で、衣服テンプレートや追加データには公開データセットを利用できます。独自テンプレートにはUVパラメータ付きのOBJが必要です。

## 実行条件

- READMEに記載の手順は、リポジトリの`src`ディレクトリから実行します。OSや必要なハードウェアの条件は、提示されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `conda env create -f environment.yml`で環境を作り、`conda activate anygarment`で有効化します。
2. SMPLHを`src/body_models`へ置くか、`config.json`の`smpl_info`を設定します。追加データを使う場合はデータセットを取得し、`config.json`の`dataset.folder`を設定します。
3. `src`へ移動して`py minimal_example.py --visualize`を実行します。独自テンプレートを使う場合はUV付き`.obj`が必要で、READMEは正規SMPLポーズへの変換に`simulation_unpose.py`とProjectiveFrictionを案内しています。

## 変更履歴

- 2026-12-25: 初回登録

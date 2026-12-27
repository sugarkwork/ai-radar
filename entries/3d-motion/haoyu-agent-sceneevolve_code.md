---
name: "SceneEvolve Code"
genre: "3d-motion"
url: "https://github.com/haoyu-agent/SceneEvolve_Code"
repo: "haoyu-agent/SceneEvolve_Code"
license: "MIT"
stars: 33
language: "Python"
created: "2026-10-27"
updated: "2026-11-23"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 8965
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順や効果は独立実測していません。実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131539542050292217"]
fetched_at: "2026-12-27T14:57:49.388332+00:00"
---

# SceneEvolve Code

## 出来ること

- 単一のRGB参照画像を使った構成的な3D再構成の実験を実行し、ハーネス進化の実験を評価できます。READMEでは、実験ごとに既定で30ラウンド、各ラウンド2件の提案を生成すると説明されています。

## 目的・背景

- README記載の論文題目は「Learning to Code the World: Harness Evolution for Compositional 3D Reconstruction」です。著者所属としてPeking Universityが記載されています。

## 依存関係

- README記載の必要要件はPython 3.11以降、Blender、Codex CLIです。セットアップ手順では仮想環境を作成して `pip install -e .` を実行し、`DASHSCOPE_API_KEY` と `OPENAI_API_KEY` を設定します。

## 実行条件

- BlenderとCodex CLIをPATH上で利用可能にするか、`config.yaml` の `blender.executable` と `proposer.command` にパスを設定します。データマニフェストには各エントリの `id`、`dataset`、`scene`、`group`、`image`、`split` が必要で、各物理シーンにつき参照画像を1枚使うとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `data/split.json` のプレースホルダー画像パスを絶対パスに置き換え、完成したマニフェストを `data/splits.json` に保存するか、`config.yaml` の `dataset.manifest` を変更します。
2. `python data.py --config config.yaml` でデータと設定を確認します。
3. `python sceneharness.py --config config.yaml --run-name experiment-01` で実験を開始します。
4. `python sceneharness.py --run-name experiment-01 --test` で評価します。

## 変更履歴

- 2026-12-27: 初回登録

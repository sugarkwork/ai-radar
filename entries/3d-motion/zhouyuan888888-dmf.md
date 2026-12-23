---
name: "DMF"
genre: "3d-motion"
url: "https://github.com/zhouyuan888888/DMF"
flags: ["unverified"]
risk_notes: "ライセンス、GPU要件、必要メモリは添付READMEでは確認できない。評価値は著者の報告であり、環境によって変動すると記載されている。 GitHub APIでライセンスを確認できていません。"
repo: "zhouyuan888888/DMF"
stars: 28
forks: 2
open_issues: 0
size_kb: 7965
language: "Python"
created: "2026-12-13"
updated: "2026-12-14"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2133910166286610916"]
fetched_at: "2026-12-23T11:05:30.695400+00:00"
---

# DMF

## 出来ること

- 人物の動作とテキストを入力し、相手の3Dリアクションを生成する。著者はInterHumanとInterXの評価結果および生成例を掲載している。

## 目的・背景

- Dual-Dynamics Modelingを用いたオンライン3D人物リアクション生成の研究実装。READMEによるとAAAI 2027に採択された。

## 依存関係

- Conda環境をenvironment.ymlで構築する。READMEではCLIP、SMPL-Xを依存関係ディレクトリに記載。学習・評価には対象データセットと評価器、評価には対応するチェックポイントを用意する。

## 実行条件

- Python研究プロジェクト。InterHumanまたはInterXのデータをREADME指定の構成に配置する。OS、GPU、メモリ要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `conda env create -f environment.yml`、`conda activate dmf` を実行する。
2. READMEに従ってデータセットと評価器を配置し、配布チェックポイントを `ckpt/` に置く。
3. InterHumanの評価例は `python -m src.test_dmf --config cfg/dmf/interhuman.yaml --ckpt ckpt/dmf/interhuman/dmf.ckpt`。学習する場合は `python -m src.train_dmf --config cfg/dmf/interhuman.yaml` を使用する。

## 変更履歴

- 2026-12-23: 初回登録

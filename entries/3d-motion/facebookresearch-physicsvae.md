---
name: "PhysicsVAE"
genre: "3d-motion"
url: "https://github.com/facebookresearch/PhysicsVAE"
repo: "facebookresearch/PhysicsVAE"
license: "unknown"
stars: 124
language: "Python"
created: "2022-04-29"
updated: "2023-01-30"
forks: 17
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19414
archived: true
flags: ["unverified"]
risk_notes: "READMEではUbuntu 20.04環境でのみ正常動作を確認したとしています。意図した設定以外での動作は保証されておらず、この候補の実用性や再現性は独立に確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135782499531862369"]
fetched_at: "2026-12-23T19:07:43.607116+00:00"
---

# PhysicsVAE

## 出来ること

- 公式READMEによると、物理シミュレーション下のキャラクター制御モデルを学習・実行できます。専門家デモの準備、world modelの事前学習、モデル全体の学習、学習済みモデルの読み込み手順が掲載されています。

## 目的・背景

- 条件付きVAEを用いた物理ベースのキャラクター制御に関するSIGGRAPH 2022論文の実行コードとして公開されています。READMEでは、既存のコントローラーから得た状態・行動のデモを利用でき、実装例ではScaDiverの模倣ポリシーでデモを生成すると説明しています。

## 依存関係

- README記載の導入コマンドは `pip install pybullet==3.1.7 ray[rllib]==1.11.0 pandas requests` です。fairmotionは別途インストール手順に従うよう案内されています。

## 実行条件

- READMEで正常動作を確認した環境はUbuntu 20.04です。Pythonの新規仮想環境の利用を推奨しています。デモ生成は単一CPUを使い、数時間かかる場合があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、fairmotionとREADME記載の依存パッケージを導入します。インストール確認には `python3 rllib_driver.py --mode load --spec data/spec/loco/loco_test.yaml --project_dir ../PhysicsVAE/` を実行します。学習済みモデルを読み込む例は `python3 rllib_driver.py --mode load --spec data/spec/loco/loco_imitation.yaml --project_dir ../PhysicsVAE/ --checkpoint SAVED_CHECKPOINT` です。

## 変更履歴

- 2026-12-23: 初回登録

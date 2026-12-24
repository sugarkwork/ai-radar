---
name: "INTACT-JEPA"
genre: "3d-motion"
url: "https://github.com/zju3dv/INTACT-JEPA"
flags: ["unverified"]
risk_notes: "投稿抜粋はINTACT-zeroに言及していますが、このリポジトリのREADMEが説明するのはINTACTです。両者の関係や、投稿で触れたINTACT-zeroの主張は、このREADMEからは確認できません。README記載の成功率などは著者の報告であり、独立実測ではありません。"
repo: "zju3dv/INTACT-JEPA"
stars: 1546
forks: 264
open_issues: 1
size_kb: 188145
language: "Python"
created: "2026-07-28"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/masahirochaen/status/2135938160941289756"]
fetched_at: "2026-12-24T07:16:58.889427+00:00"
---

# INTACT-JEPA

## 出来ること

- 行動ラベル付き・報酬なしの軌跡から、目標条件付きロボット制御に使う世界モデルを学習する実装。READMEによると、条件付き演算子で観測された物理変化と実行可能な目標意図を扱い、条件付き平均を使った探索なしの制御に対応します。学習、Direct/CEM/Guarded-A推論、評価アダプターなどを含みます。

## 目的・背景

- READMEは、従来の前向き世界モデルが「行動を実行すると何が起きるか」を予測する一方、実運用では「意図を実現する行動は何か」という逆向きの問いが必要だと説明しています。INTACTは意図と行動の対応をエンドツーエンドで学習し、広範な候補行動探索に頼らない制御を目指すとしています。

## 依存関係

- README記載の検証環境はUbuntu 22.04、Python 3.10、PyTorch 2.6.0、CUDA 12.4です。完全な学習・評価にはCUDAが必要で、CPU環境はインポートと設定の確認用とされています。

## 実行条件

- 公式LeWMデータセットを使用します。学習スクリプトはデータを暗黙にダウンロードせず、`.env`でローカルのデータセットと出力先を設定します。READMEの導入例は`bash scripts/install.sh cu124`、仮想環境の有効化、環境変数設定後に`python scripts/verify_install.py --require-cuda`を実行する手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、公式リポジトリをcloneして`cd INTACT-JEPA`、`bash scripts/install.sh cu124`を実行します。`.venv`を有効化し、`.env.example`を`.env`へコピーしてデータセットと出力先を設定します。その後`scripts/fleet_env.sh`を読み込み、`"$INTACT_PYTHON" scripts/verify_install.py --require-cuda`でCUDA環境を確認します。

## 変更履歴

- 2026-12-24: 初回登録

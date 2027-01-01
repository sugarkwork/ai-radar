---
name: "SimplerEnv"
genre: "eval"
url: "https://github.com/simpler-env/SimplerEnv"
repo: "simpler-env/SimplerEnv"
stars: 1207
forks: 208
open_issues: 36
size_kb: 16715
language: "Jupyter Notebook"
created: "2024-03-23"
updated: "2026-09-30"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2137837276742688945"]
fetched_at: "2027-01-01T11:48:38.220017+00:00"
---

# SimplerEnv

## 出来ること

- 実ロボット環境に対応するシミュレーション上で、ロボット操作ポリシーを評価する。READMEは、実環境とシミュレーションの見た目を合わせる「Visual Matching」と、背景・照明・妨害物・テーブルテクスチャなどの異なる環境で評価結果を集約する「Variant Aggregation」の2方式を説明している。Google RobotおよびWidowX向けの環境例、RT-1・RT-1-X・Octoを使う評価スクリプトも掲載されている。

## 目的・背景

- 実環境での評価は運用コストが高く効率が悪いため、物理シミュレーターを、拡張可能で再現性のある実環境評価の補完手段として利用することを目的としている。READMEは、シミュレーション評価がチェックポイント選択の定量指標や、実環境で起こりうるポリシーの挙動・失敗モードへの洞察を提供すると説明している。これらはREADMEに記載された目的・期待される用途であり、独立した実測結果としては扱っていない。

## 依存関係

- README記載の基盤はSAPIENシミュレーターとCPUベースのManiSkill2ベンチマーク。GPU並列環境にはManiSkill3統合版が案内されている。インストール手順ではリポジトリをサブモジュール付きで取得し、ManiSkill2_real2simと本パッケージをeditable installする。

## 実行条件

- READMEの前提はPython 3.10または3.11。CUDA 11.8以上13未満とNVIDIA GPUは、RT-1またはOcto推論を含むフルインストールに必要と記載されている。SAPIENがGPUを必要とするためTPUは未対応。レイトレーシングを使う環境は、RTX以外のGPUでは遅くなる場合があるとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの最小手順は、condaでPython 3.10環境を作成し、リポジトリを`--recurse-submodules`付きでclone、`numpy==1.24.4`を導入してから、`ManiSkill2_real2sim`とリポジトリ本体をそれぞれ`pip install -e .`でインストールする。その後、READMEの例のように`import simpler_env`、`simpler_env.make('google_robot_pick_coke_can')`で環境を作成し、`reset()`、`get_language_instruction()`、`step()`を呼び出して評価ループを実行する。例では行動を`env.action_space.sample()`で生成しており、実際のポリシー推論に置き換えるよう記載されている。

## 変更履歴

- 2027-01-01: 初回登録

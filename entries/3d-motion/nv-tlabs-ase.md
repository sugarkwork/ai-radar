---
name: "Adversarial Skill Embeddings (ASE)"
genre: "3d-motion"
url: "https://github.com/nv-tlabs/ASE"
repo: "nv-tlabs/ASE"
license: "unknown"
stars: 1132
language: "Python"
created: "2022-04-25"
updated: "2025-12-07"
forks: 152
open_issues: 43
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 148901
archived: false
flags: ["unverified"]
risk_notes: "READMEはこのコードベースをdeprecatedと明記し、より新しい実装としてMimicKitを案内している。README記載の手順・実行条件は独立検証していない。付属モーションデータは非商用利用に限定される。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135699444620267581"]
fetched_at: "2026-12-23T19:34:40.712825+00:00"
---

# Adversarial Skill Embeddings (ASE)

## 出来ること

- 公式READMEは、モーションデータセットを模倣するASE低レベルコントローラの学習と、それを利用したHeading・Reach・Location・Strike各タスク向け高レベルコントローラの学習・テスト手順を掲載している。READMEではコードベースをdeprecatedとし、より新しく使いやすい実装としてMimicKitを案内している。

## 目的・背景

- 論文「ASE: Large-Scale Reusable Adversarial Skill Embeddings for Physically Simulated Characters」に対応するコード。READMEの説明では、モーションクリップ模倣で学習した低レベルコントローラをタスク別の高レベルコントローラから利用する。

## 依存関係

- README記載の導入手順はIsaac Gymをダウンロードしてそのインストール手順に従い、その後 `pip install -r requirements.txt` を実行する。

## 実行条件

- READMEはPythonから `ase/run.py` を実行する例を示し、Isaac Gymの導入を前提としている。OS、対応Python版、具体的な依存パッケージ版はREADME本文に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの事前学習例: `python ase/run.py --task HumanoidAMPGetup --cfg_env ase/data/cfg/humanoid_ase_sword_shield_getup.yaml --cfg_train ase/data/cfg/train/rlg/ase_humanoid.yaml --motion_file ase/data/motions/reallusion_sword_shield/dataset_reallusion_sword_shield.yaml --headless`。学習済みASE低レベルコントローラでHeadingタスクを実行する例: `python ase/run.py --test --task HumanoidHeading --num_envs 16 --cfg_env ase/data/cfg/humanoid_sword_shield_heading.yaml --cfg_train ase/data/cfg/train/rlg/hrl_humanoid.yaml --motion_file ase/data/motions/reallusion_sword_shield/RL_Avatar_Idle_Ready_Motion.npy --llc_checkpoint ase/data/models/ase_llc_reallusion_sword_shield.pth --checkpoint ase/data/models/ase_hlc_heading_reallusion_sword_shield.pth`。`--headless` は表示を無効にし、表示する場合は外すとREADMEにある。

## 変更履歴

- 2026-12-23: 初回登録

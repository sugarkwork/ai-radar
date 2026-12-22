---
name: "InterMask"
genre: "3d-motion"
url: "https://github.com/gohar-malik/InterMask"
flags: ["unverified"]
risk_notes: "実用性・再現性は未確認。READMEによると足のIK補正は失敗する場合がある。対応OSと必要GPUメモリはREADMEに記載なし。"
repo: "gohar-malik/InterMask"
stars: 56
forks: 6
open_issues: 0
size_kb: 1227
language: "Python"
created: "2024-10-10"
updated: "2025-09-08"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134121560663281688"]
fetched_at: "2026-12-22T14:42:27.779967+00:00"
---

# InterMask

## 出来ること

- テキストプロンプトから2人の相互作用モーションを生成する。各人物の関節データをNPY形式、スティック人物のアニメーションを2視点のMP4形式で出力する。

## 目的・背景

- 人物間の動作を生成する研究プロジェクト。著者はICLR 2025の論文として紹介している。VQ-VAEとInter-M Transformerを使用する。

## 依存関係

- Conda環境をenvironment.ymlから作成する。事前学習済みモデルの取得にはgdownを使用する。InterHumanまたはInter-Xのデータセットが必要で、Inter-XではSMPL-Xモデルも指定の場所に配置する。

## 実行条件

- 著者によるテスト環境はPython 3.7.7、PyTorch 1.13.1。推論例ではGPU ID 0を指定する。学習時はVQ-VAEを先に学習し、その後Transformerを学習する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリ内で `conda env create -f environment.yml`、`conda activate intermask` を実行する。
2. `python prepare/download_models.py` で学習済みモデルを取得する。
3. READMEに従ってデータセットを配置する。
4. `prompts.txt` に1行ずつプロンプトを書く。
5. `python infer.py --gpu_id 0 --dataset_name interhuman --name trans_default` を実行する。
6. `checkpoints/interhuman/trans_default/animation_infer/` を確認する。

## 変更履歴

- 2026-12-22: 初回登録

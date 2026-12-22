---
name: "TMR: Text-to-Motion Retrieval"
genre: "3d-motion"
url: "https://github.com/Mathux/TMR"
flags: ["unverified"]
risk_notes: "READMEでは、動作入力はHumanML3D Guo features形式とされ、デモにはデータセットのエンコードが必要。READMEの例で示す類似度は作者の記述で、独立した実測ではない。"
repo: "Mathux/TMR"
stars: 321
forks: 28
open_issues: 3
size_kb: 5059
language: "Python"
created: "2023-04-27"
updated: "2023-12-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134106446061342979"]
fetched_at: "2026-12-22T16:10:58.628019+00:00"
---

# TMR: Text-to-Motion Retrieval

## 出来ること

- テキストと3D人体動作をそれぞれ符号化し、類似度を計算して動作を検索する。READMEには、テキストと.npy形式の動作特徴量の類似度計算、および検索デモの起動手順がある。

## 目的・背景

- 作者らのICCV 2023論文「TMR: Text-to-Motion Retrieval Using Contrastive 3D Human Motion Synthesis」の公式PyTorch実装。READMEでは、テキスト記述と動作系列を共通の表現に写像する手法として説明されている。

## 依存関係

- README記載のパッケージはPyTorch Lightning、einops、hydra-core、hydra-colorlog、orjson、tqdm、scipy。PyTorchのインストール後にrequirements.txtをインストールする手順。

## 実行条件

- READMEではPython 3.10.12、PyTorch 2.0.1でテストしたと記載。動作入力はHumanML3D Guo features形式の.npyファイル。READMEにはHumanML3Dデータセットと特徴量の準備手順があり、事前学習済みモデルの取得コマンドも掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の事前学習済みモデルを使う場合、`bash prepare/download_pretrain_models.sh`でモデルを取得する。テキストと動作の類似度は`python text_motion_sim.py run_dir=RUN_DIR text=TEXT npy=/path/to/motion.npy`で計算できる。検索デモは`python encode_dataset.py run_dir=RUN_DIR`でデータセットを符号化してから`python app.py`を起動する。

## 変更履歴

- 2026-12-22: 初回登録

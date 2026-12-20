---
name: "DiffSensei"
genre: "image-gen"
url: "https://github.com/jianzongwu/DiffSensei"
repo: "jianzongwu/DiffSensei"
license: "unknown"
stars: 934
language: "Python"
created: "2024-12-03"
updated: "2025-02-05"
forks: 104
open_issues: 33
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 54451
archived: false
flags: ["unverified"]
risk_notes: "READMEは参照学習コードについて「still in the testing phase」「cannot be guaranteed to run without adjustments」と説明している。実用性・再現性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:25:48.719972+00:00"
---

# DiffSensei

## 出来ること

- 公式READMEは、DiffSenseiについて、キャラクター画像を使ったカスタマイズや外観の変更に対応する、可変解像度（辺の長さ64〜2048）の白黒漫画パネル生成を説明している。これはREADMEに記載された機能説明であり、独立した品質評価ではない。

## 目的・背景

- 多モーダルLLMと拡散モデルを組み合わせたカスタマイズ可能な漫画生成を掲げる研究プロジェクト。READMEはチェックポイント、データセット、推論コードと、t2i・condition・MLLMの参照学習コードを案内している。

## 依存関係

- READMEの導入例はCondaでPython 3.11環境を作成し、PyTorch関連パッケージとCUDA 12.1、Diffusers・Transformers・Accelerate、xformers、requirements.txt、gradio-image-prompterを導入する。

## 実行条件

- READMEのGradio推論例は、チェックポイントをcheckpoints/diffsenseiに配置して実行する。MLLMなしの版はgradio_wo_mllm.pyを使い、READMEは小〜中サイズのパネル、batch-size=1で単一の24GB RTX 4090 GPU上で実行できると述べている。これはREADMEの記述で、実機確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：
```bash
conda create -n diffsensei python=3.11
conda activate diffsensei
conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch -c nvidia
conda install -c conda-forge diffusers transformers accelerate
pip3 install -U xformers --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
pip install gradio-image-prompter
```
DiffSenseiのチェックポイントを`checkpoints/diffsensei`に配置した後、次のコマンドでGradio推論を起動する。
```bash
CUDA_VISIBLE_DEVICES=0 \
python -m scripts.demo.gradio \
  --config_path configs/model/diffsensei.yaml \
  --inference_config_path configs/inference/diffsensei.yaml \
  --ckpt_path checkpoints/diffsensei
```
MLLMなしの版では`python -m scripts.demo.gradio_wo_mllm`を使う。

## 変更履歴

- 2026-12-20: 初回登録

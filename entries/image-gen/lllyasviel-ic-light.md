---
name: "IC-Light"
genre: "image-gen"
url: "https://github.com/lllyasviel/IC-Light"
repo: "lllyasviel/IC-Light"
license: "Apache-2.0"
stars: 8610
language: "Python"
created: "2024-05-07"
updated: "2025-02-20"
forks: 532
open_issues: 113
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 71811
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、同梱設定で使われる BRIA RMBG 1.4 は非商用利用と説明されている。商用利用時は別の背景除去ツールへの置き換えが必要とされる。代替ツールの条件や実際の動作は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135053243931582518"]
fetched_at: "2026-12-21T18:45:49.682325+00:00"
---

# IC-Light

## 出来ること

- 公式READMEによると、前景画像を入力として、テキスト条件または背景条件で照明を変更するモデルを提供する。テキスト条件モデルではプロンプトと Lighting Preference を使う例がある。READMEにある結果画像や効果の説明は作者による提示であり、独立した実測ではない。

## 目的・背景

- READMEは IC-Light を「Imposing Consistent Light」の略とし、潜在空間のMLPを用いて照明の一貫性を学習時に課したと説明する。これはREADMEに記載された作者側の技術説明である。

## 依存関係

- READMEの起動手順では conda 環境、Python 3.10、PyTorchおよびtorchvisionのCUDA 12.1向け配布元、requirements.txtを使用する。モデルは自動ダウンロードと記載されている。

## 実行条件

- READMEの手順は conda と CUDA 12.1向けPyTorchインストールを指定する。対応OS、必要GPU、VRAMなどの条件は提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの記載順に実行する: `git clone https://github.com/lllyasviel/IC-Light.git` → `cd IC-Light` → `conda create -n iclight python=3.10` → `conda activate iclight` → `pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121` → `pip install -r requirements.txt` → `python gradio_demo.py`。背景条件デモは最後を `python gradio_demo_bg.py` にする。実機での動作は未確認。

## 変更履歴

- 2026-12-22: 初回登録

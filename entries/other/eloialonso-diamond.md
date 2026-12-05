---
name: "DIAMOND"
genre: "other"
url: "https://github.com/eloialonso/diamond"
repo: "eloialonso/diamond"
license: "MIT"
stars: 2132
language: "Python"
created: "2024-05-19"
updated: "2024-12-06"
forks: 170
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 48
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/heyrimsha/status/2124818450749239640"]
fetched_at: "2026-11-24T00:31:01.731872+00:00"
---

# DIAMOND

> 出典の確認日時: 2026-11-24 00:30 UTC ～ 2026-11-24 00:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、DIAMONDは拡散モデルの世界モデル内で強化学習エージェントを学習する仕組みです。Atariの事前学習済み世界モデルと方策を試せます。また、CSGOの世界モデルを試す手順も記載されています。

## 目的・背景

- 論文「Diffusion for World Modeling: Visual Details Matter in Atari」に関連する研究リポジトリです。READMEは、エージェントが世界モデル内の自己回帰的な想像環境で動くと説明しています。

## 依存関係

- README記載の導入手順ではMiniconda、Python 3.10、`requirements.txt`の依存パッケージを使います。事前学習済みの世界モデルと方策はHugging Face Hubからダウンロードされます。

## 実行条件

- READMEにはAtariの事前学習済みモデルを試す方法と、CUDAで学習を開始する例が記載されています。CSGOの実行ではApple Siliconの場合、MPSのCPUフォールバック設定が必要とされています。Atari ROMは依存関係の導入時にダウンロードされ、利用許諾を得ていることが前提です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/eloialonso/diamond.git`、`cd diamond`、`conda create -n diamond python=3.10`、`conda activate diamond`、`pip install -r requirements.txt`を実行し、`python src/play.py --pretrained`でAtariの事前学習済みモデルを試します。

## 変更履歴

- 2026-12-05: 初回登録

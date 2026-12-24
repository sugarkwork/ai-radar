---
name: "NVIDIA SoloSpec"
genre: "model-serving"
url: "https://github.com/NVlabs/SoloSpec"
repo: "NVlabs/SoloSpec"
license: "MIT"
stars: 215
language: "Python"
created: "2026-12-03"
updated: "2026-12-15"
forks: 22
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11651
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2133833061431128152"]
fetched_at: "2026-12-24T18:44:29.001033+00:00"
---

# NVIDIA SoloSpec

## 出来ること

- READMEによると、LoRAアダプターが複数トークンを並行して提案し、凍結されたターゲットモデルが保持するトークンを検証する。two-pass方式はドラフトと検証を順に行い、one-pass方式は同一のforward passで現在の提案を検証しながら次の提案を作る。README掲載のモデル一覧にはQwen3.8-27B、DiffusionGemma 26B-A4B、Nemotron 3.5 Lightning 30B-A3Bなどがあり、PyTorchやSGLang等の推論例が案内されている。

## 目的・背景

- 言語モデルが同じ重みを使ってドラフトと検証を行う推論手法を提供する。READMEは、PyTorchのFibonacciデモを可視化用と位置づけ、論文でのQwen3.8-27Bのデコードスループット測定にはSGLangベースの推論エンジンを使ったと説明している。

## 依存関係

- PyTorchデモはREADMEからdocs/PYTORCH.mdの依存関係インストール手順を参照する。提示されたREADMEだけでは依存パッケージの一覧を確認できない。

## 実行条件

- READMEのQwen3.8-27B PyTorchデモはリポジトリルートから実行し、PYTHONPATHに$PWD/pytorchを設定してpython -m solospec.litetree_replay --trace fibonacci.htmlを実行する。これは可視化デモの手順で、READMEは論文のスループット測定にはSGLangベースの推論エンジンを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリルートでPyTorch依存関係をdocs/PYTORCH.mdに従ってインストールし、`export PYTHONPATH="$PWD/pytorch"`の後に`python -m solospec.litetree_replay --trace fibonacci.html`を実行する。READMEはSGLangでの実行手順も案内している。

## 変更履歴

- 2026-12-24: 初回登録

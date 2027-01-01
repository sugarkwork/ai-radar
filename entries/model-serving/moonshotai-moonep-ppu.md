---
name: "MoonEP for PPU"
genre: "model-serving"
url: "https://github.com/MoonshotAI/MoonEP-PPU"
repo: "MoonshotAI/MoonEP-PPU"
license: "MIT"
stars: 4
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 263
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2138519886578278800"]
fetched_at: "2027-01-01T02:04:50.816155+00:00"
---

# MoonEP for PPU

## 出来ること

- MoEモデルのexpert-parallel計算で、負荷の高いexpertをPPU間に複製して計算負荷を分散する。READMEによると、既定では各rankがパディング前にS×K行を処理する。

## 目的・背景

- READMEは、expert-parallel計算の負荷を複製expertによって均衡化するライブラリとして説明している。

## 依存関係

- README記載: PPU対応PyTorch、PPU SDK、setuptools、wheel、pytest。

## 実行条件

- README記載: Linux、Python 3.10以降、PPU SDK（2.2でテスト）。CUDA版とは別の環境を使う。SDKは実行時にも必要で、初回使用時にhgccでカーネルをコンパイルする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリルートでPPU SDKのenvsetup.shを読み込み、setuptools・wheel・pytestを導入し、`python -m pip install --use-pep517 --no-build-isolation -e .`を実行する。READMEの例では、2 PPUを使い`python -m torch.distributed.run`から指定のpytest smoke testを起動する。各shapeとlaunch configurationをgraph capture前にwarm-upする。

## 変更履歴

- 2027-01-01: 初回登録

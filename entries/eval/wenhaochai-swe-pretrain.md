---
name: "SWE-PreTrain"
genre: "eval"
url: "https://github.com/wenhaochai/swe-pretrain"
repo: "wenhaochai/swe-pretrain"
license: "MIT"
stars: 24
language: "Python"
created: "2026-12-01"
updated: "2026-12-21"
forks: 3
open_issues: 1
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 3171
archived: false
flags: ["unverified"]
risk_notes: "競技ルールはREADME時点で策定中とされている。ルールの確定内容や、記載された手順の実用性・再現性は確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130516291823759392"]
fetched_at: "2026-12-28T20:32:03.101071+00:00"
---

# SWE-PreTrain

## 出来ること

- 固定コーパスのソフトウェア開発軌跡を用いてモデルを学習し、ツール呼び出し引数の予測をAgenticBPBで評価するベンチマーク。READMEにはデータ構築、ローカル評価、提出モデルのインターフェースと梱包手順が記載されている。

## 目的・背景

- READMEによると、公開開発データセットの評価ではなく、異なるモデルが未見のGitHubリポジトリで生成した非公開軌跡で汎化性能を評価する設計。競技ルールは策定中と記載されている。

## 依存関係

- READMEの手順ではPythonパッケージのインストールを行う。開発データ構築の既定手順はCUDA対応PyTorchとkernelsによるFlashAttention-3カーネルの事前取得を要求し、学習・評価例は8基のH100 80GBノードを前提としている。

## 実行条件

- README記載のローカル学習・dev評価例は8xH100ノードを使用。judgeはオフライン実行で、外部データや事前学習済み重みを使わない規則が示されている。ベースラインの一部はHopper CUDA GPUを必要とする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `python -m unittest discover -s tests` でCPUテストを実行し、続いて `python -m swe_pretrain.judge --mode train --submission baselines/qwen3_130m --data ./swe_pretrain_data --out ./runs/qwen3_130m` で学習とdev評価を行う。開発データの構築には `data/download_dev.py`、`data/convert.py`、`data/build_splits_fast.py` の順で実行するコマンドが掲載されている。

## 変更履歴

- 2026-12-28: 初回登録

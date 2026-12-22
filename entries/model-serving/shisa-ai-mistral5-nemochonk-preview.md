---
name: "Mistral5-NemoChonk-Preview"
genre: "model-serving"
url: "https://github.com/shisa-ai/Mistral5-NemoChonk-Preview"
repo: "shisa-ai/Mistral5-NemoChonk-Preview"
license: "Apache-2.0"
language: "Python"
created: "2026-12-18"
updated: "2026-12-20"
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク、品質評価、正確性確認はリポジトリ作者の報告であり、独立に検証されていません。記載された手順の実用性・再現性も未確認です。"
stars: 2
forks: 0
open_issues: 0
size_kb: 60733
commits_30d: 22
commits_90d: 22
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134409454720270585"]
fetched_at: "2026-12-21T16:51:01.080555+00:00"
---

# Mistral5-NemoChonk-Preview

## 出来ること

- READMEは、Mistral 5 Nano (95B-A7B) を単一のNVIDIA RTX PRO 6000 Blackwell（SM120、96 GiB）で提供するための、このfork固有の調整と実行手順を説明しています。作者は性能測定、品質チェック、回帰確認の結果も掲載しています。これらの結果は作者の報告です。

## 目的・背景

- 作者は、SM120での初期動作を起点に、カーネルやCUDA graph、量子化ターゲットなどを調整して性能を高める取り組みとして説明しています。READMEには比較条件や一部の測定上の限界も記されています。

## 依存関係

- READMEのSM120向け手順ではGit、uv、CUDA 13.x toolkit（nvccをPATHに設定）、互換性のあるNVIDIA driverを挙げています。Python 3.13.18の仮想環境を作り、requirements/build/cuda.txtからビルド依存関係を導入します。

## 実行条件

- READMEのfork固有手順はLinuxとRTX PRO 6000 Blackwell（SM120）を対象にしています。CUDAアーキテクチャを12.0に指定してソースビルドし、複数GPU環境ではCUDA_VISIBLE_DEVICESでGPUを選ぶよう記載されています。ホストメモリ不足時はMAX_JOBSを下げる案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の順に、リポジトリをcloneして移動し、Python 3.13.18のuv環境を作成・有効化します。requirements/build/cuda.txtを導入し、TORCH_CUDA_ARCH_LIST="12.0"を設定してuv pip install -e . --no-build-isolationを実行します。最後にpythonでtorchとvllmの場所およびGPU capabilityを表示し、READMEではcheckout内のvllm/__init__.pyと(12, 0)を確認するよう案内しています。サーバー起動例はREADMEの「Serve Nano」節にありますが、提示されたREADME本文はそのコマンド途中で終わっているため、起動コマンド全体はここでは記載していません。

## 変更履歴

- 2026-12-22: 初回登録

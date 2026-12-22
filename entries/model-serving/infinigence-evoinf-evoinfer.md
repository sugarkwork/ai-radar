---
name: "EvoInfer"
genre: "model-serving"
url: "https://github.com/infinigence/EvoInf-EvoInfer"
repo: "infinigence/EvoInf-EvoInfer"
flags: ["unverified"]
risk_notes: "性能・精度の結果は作者による報告。対象はNVIDIA GPU上の特定構成であり、元投稿のHuawei Ascend、MetaX、Hygon、Moore Threads対応は添付READMEでは確認できない。明示的な非対応とも判断できない。 GitHub APIでライセンスを確認できていません。"
stars: 34
forks: 6
open_issues: 0
size_kb: 2682
language: "Python"
created: "2026-12-16"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134124076230955437"]
fetched_at: "2026-12-22T14:46:20.319282+00:00"
---

# EvoInfer

## 出来ること

- LLM推論サービスをプロファイルし、ワークロードを記録して再生し、外部エージェントにカーネルとデコーダ層の調整を委ねる参照実装。候補を統合し、エンドツーエンドのA/Bテストで性能と出力品質を評価する。achievement/にはvLLM・SGLang向けの独立したプラグインを収録。READMEはNVIDIA GPU上のSGLang 0.5.23との比較結果を報告している。

## 目的・背景

- 推論最適化の探索から統合、受け入れ評価までを自動化する。実機実行には既存のサービングエンジンプラグインまたは編集可能なエンジンのGitリポジトリを事前に用意する。

## 依存関係

- カーネル調整の既定オプティマイザはEvoKernel。genericや独自のplugin:オプティマイザにも対応するとREADMEに記載。独立プラグインの例ではSGLang環境にPythonパッケージをインストールする。

## 実行条件

- モックのクイックスタートはGPU不要。実GPU実行には外部ワークスペース、モデル重み、環境固有の設定、サービングエンジンとの統合が必要。新規構成ではコーディングエージェントの利用を作者が推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下で `bash examples/quickstart-mock-hiker/run_example.sh` を実行。実GPUでは `python3 harness/run.py scaffold ../my-experiment --workflow staged` で外部ワークスペースを作り、campaign.json、accept-site.json、scripts/run_agent.shを設定する。`python3 harness/run.py check ../my-experiment/campaign.json` で確認後、`plan`、`run` の順に実行し、`watch` またはreport.mdで進捗を確認する。

## 変更履歴

- 2026-12-22: 初回登録

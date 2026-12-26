---
name: "JevBot: Embodied Decision Models as Efficient Robot-Use Agents"
genre: "agent-framework"
url: "https://github.com/AIGeeksGroup/JevBot"
flags: ["unverified"]
risk_notes: "READMEはRLBench-18で成功率59.1%と述べていますが、添付READMEの論文リンクは arXiv の `xxx` で、結果を独立確認できていません。実用性・再現性は未確認です。 GitHub APIでライセンスを確認できていません。"
repo: "AIGeeksGroup/JevBot"
stars: 4
forks: 0
open_issues: 0
size_kb: 340795
language: "Python"
created: "2026-10-05"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 6
commits_90d: 39
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2136558769954005227"]
fetched_at: "2026-12-26T06:03:33.226230+00:00"
---

# JevBot: Embodied Decision Models as Efficient Robot-Use Agents

## 出来ること

- READMEによると、次のロボットアームのキーフレームについて8つの選択式質問に1回の推論で回答し、モーションプランナーがアームを動かすロボット操作エージェントです。READMEはRLBench-18で成功率59.1%と報告していますが、この数値は作者側の記述です。

## 目的・背景

- キーフレームを使った模倣学習（BC）の後、シミュレーション上のロールアウトと二値タスク報酬を使った強化学習（RL）で学習する構成です。READMEには、最終モデルでGRPOとDAPO更新を使う手順が掲載されています。

## 依存関係

- READMEのセットアップ手順は、CoppeliaSim 4.1.0、PyRep、RLBench、ベースの意思決定モデルをダウンロードします。NVIDIA向けにはCUDA 12.8とSlurm、AMD向けにはROCm 7.1の手順があります。

## 実行条件

- リポジトリのルートから実行し、`JEVBOT_ROOT`に作業ディレクトリを設定します。READMEではコマンドが既定で4 GPUを使用し、`JEVBOT_GPUS`で変更できるとしています。NVIDIA構成はSlurmジョブ、AMD構成はbashで実行する例です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのシミュレーション評価例では、`$JEVBOT_ROOT/conda/bin/hf download AIGeeksGroup/JevBot --local-dir $JEVBOT_ROOT/weights`で重みを取得し、`W=$JEVBOT_ROOT/weights/rl/2_40updates`を設定した後、`$RUN jobs/kf_eval.sbatch final $W`を実行します。環境構築や評価はREADME記載の条件に依存します。

## 変更履歴

- 2026-12-26: 初回登録

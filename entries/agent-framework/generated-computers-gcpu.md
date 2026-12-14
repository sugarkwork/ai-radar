---
name: "GCPU"
genre: "agent-framework"
url: "https://github.com/Generated-Computers/GCPU"
repo: "Generated-Computers/GCPU"
license: "Apache-2.0"
stars: 199
language: "Python"
created: "2026-12-09"
updated: "2026-12-14"
forks: 22
open_issues: 0
commits_30d: 44
commit_cadence: "daily"
commits_90d: 44
size_kb: 4368
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・セキュリティ数値は作者の報告で、独立した再現確認はしていない。比較条件や検証手順の詳細はREADMEの該当記載だけでは確認できない。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/linfeng733/status/2132418481287258526"]
fetched_at: "2026-12-14T11:02:46.479082+00:00"
---

# GCPU

## 出来ること

- 公式READMEでは、エージェントのスケジューラ、メモリ、ファイル、シェル、ツールをGPU上に置く構成を説明している。GPUメモリ上のワークスペースで `bash`、`git`、`python3`、`sqlite3` を使う例や、コーディングエージェント、並列パッチ探索、機密データ向けエージェントなどの利用例を掲載。性能・暗号化に関する数値はREADMEに記載された作者の報告。

## 目的・背景

- READMEは、一般的なエージェントサーバーでは各ツール実行のたびにGPUとCPU側の処理系を往復すること、またデータがホストメモリに平文で置かれることを課題として挙げる。GCPUはエージェントの処理をGPU上のCUDA graph内で実行する設計として説明されている。

## 依存関係

- READMEに記載された構成要素はCUDA、vLLMのカーネル、および例で使用するGPU上のツール（`bash`、`git`、`python3`、`sqlite3`）。ホスト側の実プロセスやネットワークを必要とする一部のツール呼び出しには、任意のhost jailを使う。

## 実行条件

- READMEはCUDA 12.8とNVIDIA A100の表示を掲げ、例の実行コマンドとして `python3 examples/01_backtracking_coding_agent.py --gpu 0` および `python3 examples/03_confidential_enclave_agent.py --gpu 0` を掲載している。全環境での動作条件はREADMEの記載だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例を実行する手順: `python3 examples/01_backtracking_coding_agent.py --gpu 0`。これはREADMEに示されたコマンドであり、ここでは実行確認していない。

## 変更履歴

- 2026-12-14: 初回登録

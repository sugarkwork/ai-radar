---
name: "Termination Lag: Coding Agents Solve Early but Stop Late"
genre: "eval"
url: "https://github.com/musacim/termination-lag"
repo: "musacim/termination-lag"
license: "MIT"
stars: 0
language: "Python"
created: "2026-11-16"
updated: "2026-11-19"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 620
archived: false
flags: ["unverified"]
risk_notes: "READMEの主な結果は著者らの報告であり、ここでは独立に再実行・検証していない。完全な軌跡データの取得と再計算にはHugging Faceデータセットおよび追加依存関係が必要。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123008326120177838"]
fetched_at: "2026-12-24T02:29:12.079133+00:00"
---

# Termination Lag: Coding Agents Solve Early but Stop Late

## 出来ること

- エージェント実行中の各ステップでリポジトリのパッチを保存し、異なるパッチをSWE-benchの公式テストで採点して、最初の正解パッチから実行終了までのステップ数を測定する。READMEには、タスクごとのステップ別採点結果、初回編集・初回正解・停止ステップ、終了時の合否などの記録形式と、集計結果の再計算手順が掲載されている。

## 目的・背景

- コーディングエージェントが正解パッチを得た後も実行を続ける現象をtermination lagとして分析する研究のコード、プロンプト、結果データを公開している。README記載の研究結果は著者らによる報告。

## 依存関係

- README記載の結果表再計算はPython 3のみで依存関係なし。Hugging Face軌跡からの再計算はhuggingface_hubとpyarrowが必要で、コンテキスト増加量の推定にはtokenizersも必要。

## 実行条件

- 結果表の再計算は `python scripts/reproduce_table.py`。Hugging Face軌跡からの再計算は依存パッケージを導入後 `python scripts/from_hf.py`。`code/` の解析スクリプトは未公開のraw run foldersを対象とし、パスを環境変数 `TL_ROOT` から読む。ステップごとの採点コードはApptainerを使うとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Python 3で `python scripts/reproduce_table.py` を実行すると、公開済み `results/per_task` からREADMEの結果表を再計算できる。軌跡データから再計算する場合は `huggingface_hub` と `pyarrow` を導入して `python scripts/from_hf.py` を実行する。

## 変更履歴

- 2026-12-24: 初回登録

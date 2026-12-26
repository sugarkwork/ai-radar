---
name: "Aurora-R1（学習・評価コード）"
genre: "finance-quant"
url: "https://github.com/austin-starks/halo"
repo: "austin-starks/halo"
license: "unknown"
stars: 86
language: "Python"
created: "2026-12-01"
updated: "2026-12-13"
forks: 23
open_issues: 0
commits_30d: 79
commit_cadence: "daily"
commits_90d: 100
size_kb: 71168
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・コスト数値は作者の報告で、独立検証は確認できていない。提示されたREADME範囲では、このリポジトリ自体のライセンス条件を確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132373286671532538"]
fetched_at: "2026-12-26T20:29:28.395987+00:00"
---

# Aurora-R1（学習・評価コード）

## 出来ること

- READMEでは、Inkling-2-Mini向けLoRAアダプタAurora-R1の学習・評価と、取引戦略生成、ツール呼び出し、制約遵守の評価を扱う。ベンチマーク再現コマンドとして `python aurora/scripts/reproduceBenchmarks.py --rebacktest` を示している。

## 目的・背景

- 作者は、アルゴリズム取引のワークフローで使う小型モデルを後学習し、複数の取引関連タスクを評価する目的を説明している。READMEにある性能比較や推論コストは作者による報告である。

## 依存関係

- READMEのベンチマーク再現手順では、Python仮想環境を作成し、`numpy`、`pandas`、`pyarrow`、`huggingface_hub` をインストールする。

## 実行条件

- READMEはノートPCでGPU・APIキーなしにベンチマーク数値を再現できると説明し、Python 3の仮想環境を使うコマンドを掲載している。この実行条件と再現結果は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順は `git clone https://github.com/austin-starks/halo.git`、リポジトリへ移動、`python3 -m venv .venv`、仮想環境の有効化、`pip install numpy pandas pyarrow huggingface_hub`、`python aurora/scripts/reproduceBenchmarks.py --rebacktest` の順。

## 変更履歴

- 2026-12-26: 初回登録

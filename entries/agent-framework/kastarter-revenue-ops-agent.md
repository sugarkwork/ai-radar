---
name: "revenue-ops-agent"
genre: "agent-framework"
url: "https://github.com/Kastarter/revenue-ops-agent"
repo: "Kastarter/revenue-ops-agent"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 8
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行例・数値・夜間エージェントによるPR作成は独立に検証していない。READMEは本リポジトリを実行可能な伴走ワークスペースと説明する一方、投稿の「PR #1で夜間エージェントがルールを補完」はREADME上では例示された差分と人間の承認待ちとして記述されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136960613037523228"]
fetched_at: "2026-12-27T04:47:47.183155+00:00"
---

# revenue-ops-agent

## 出来ること

- 請求CSVとCRM CSVの照合手順を、`skills/weekly-revenue-check.md` の平易な指示と `data/` の業務データで示す。READMEの例では `credit_note` を負の金額として扱い、`void` と `TEST-99` を除外し、合計差異を算出する。`checks/reconcile.py` は整数セントで検査し、未対応の請求行種別がある場合に失敗する。回帰評価ランナーも含む。

## 目的・背景

- 複雑なマルチエージェントのグラフや多数のツール定義に頼らず、構造化されたフォルダー、自然言語の業務手順、read/write/bash の基本操作でエージェントを構成する方法を示す伴走ワークスペース。READMEは、単一フォルダーでの導入・正確性・安定性の例と、関連エージェント間のルール分岐や外部検証という拡張時の課題を説明している。

## 依存関係

- READMEによると、Stage 1 はフォルダーを扱えるAIツールを使う構成。Stage 2 の照合スクリプトは Python 3 標準ライブラリのみを使用し、`pip install` は不要。

## 実行条件

- READMEの手順は `INDEX.md`、`data/`、`skills/` をフォルダー対応AIツールに渡して照合を依頼する。決定的な検査には Python 3 を使用する。ローカルのエクスポート用CLIはサンプルCSVを `/tmp` にコピーする。READMEはローカルツールが端末の権限とネットワークアクセスを継承すると注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、フォルダー対応AIツールで `revenue-ops-agent/` を開く。
2. `skills/weekly-revenue-check.md` に従い `data/billing.csv` と `data/crm.csv` を照合するよう依頼する。
3. Python 3 環境で `python3 checks/reconcile.py <billing.csv> <crm.csv>` を実行して決定的な検査を行う。README掲載のエクスポート例は `./tools/export-billing --out /tmp/billing.csv` と `./tools/export-crm --out /tmp/crm.csv`。

## 変更履歴

- 2026-12-27: 初回登録

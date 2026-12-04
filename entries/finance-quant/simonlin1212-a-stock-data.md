---
name: "a-stock-data"
genre: "finance-quant"
url: "https://github.com/simonlin1212/a-stock-data"
repo: "simonlin1212/a-stock-data"
license: "Apache-2.0"
stars: 12083
language: "Python"
created: "2026-05-11"
updated: "2026-11-03"
forks: 2186
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 26
size_kb: 1274
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく紹介で、各データソースの現時点での稼働状況や取得データの正確性は独立確認していない。iwencaiは認証が必要とREADMEに記載。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/bkdgiffug/status/2120102667938943414"]
fetched_at: "2026-11-28T11:27:52.638984+00:00"
---

# a-stock-data

## 出来ること

- READMEによると、A株および関連市場のデータ取得用に15層・87エンドポイント・34データソースをまとめたツールキット。株価・K線、研報、財務、公告、ニュース、ETF・オプション、先物、マクロ指標、可転債などを扱い、データソースの代替手段も案内する。

## 目的・背景

- READMEでは、分散したデータソースごとのパラメーターや取得上の細かな処理を包み、AIコーディング助手から利用できるSkillファイルとして説明している。

## 依存関係

- README記載の導入コマンドは `pip install mootdx requests pandas stockstats numpy baostock xlrd openpyxl`。READMEはV3.9で新規依存の追加はないとしている。

## 実行条件

- README記載のPython要件は3.9以上。Claude Code、Codex、OpenClawなどのAIコーディング助手での利用を案内し、Codex等ではSKILL.mdをシステムプロンプトまたはプロジェクトのコンテキストに貼り付ける方法を示している。iwencaiを除き認証不要との説明がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、ClaudeのSkillディレクトリを作成し、GitHubのraw URLからSKILL.mdを取得して、列挙されたPython依存パッケージをインストールする。例として、インストール後にClaude Codeで「帮我看看 688017 的估值」と依頼する方法を挙げている。

## 変更履歴

- 2026-12-04: 初回登録

---
name: "/quant — Quantitative research for your agent"
genre: "finance-quant"
url: "https://github.com/trigga6006/quant"
repo: "trigga6006/quant"
license: "unknown"
stars: 1
language: "Python"
created: "2026-05-29"
updated: "2026-06-07"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2185
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明に基づく登録。実機での動作、出力の正確性、投資判断上の有効性は独立検証していない。リポジトリのライセンスは取得情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hxsj64/status/2137121598272647622"]
fetched_at: "2026-12-27T10:35:57.627222+00:00"
---

# /quant — Quantitative research for your agent

## 出来ること

- 公式READMEによると、株式、ETF、暗号資産、商品、為替、金利、オプション、ファンド、セクター、材料、ポートフォリオを調査し、出典付きの意思決定支援レポートを作成する。根拠台帳、ローカル価格データに基づく統計・チャート、資産ごとに更新・版管理する調査記録、強気・基本・弱気シナリオと無効化条件・監視トリガーを扱う。READMEは売買推奨ではないと説明している。

## 目的・背景

- READMEは、無料の情報源を基本に、重要な主張を根拠台帳または計算成果物へ結び付け、データ欠落や古さがある場合は明示して確信度を下げる調査ワークフローとして紹介している。有料データは利用者が明示的に提供した場合を除き対象外と記載。

## 依存関係

- READMEに示された実行例はPythonスクリプトを呼び出す。その他の依存関係は添付READMEから確認できない。

## 実行条件

- READMEの例ではPythonで `quant-research/scripts/quant_research.py` を実行し、調査記録の初期化、日付と終値を含むCSV価格データの分析、根拠台帳CSVの検証を行う。対応OS、Pythonの必要バージョン、追加依存パッケージはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例：`python quant-research/scripts/quant_research.py init-dossier --asset NVDA --asset-type equity --root research` で調査記録を作成。価格分析は `analyze-prices --prices path/to/prices.csv --out-dir research/NVDA/quant`、根拠台帳の検証は `validate-ledger --ledger research/NVDA/evidence-ledger.csv` を実行する。全体の手順と出力仕様は `quant-research/SKILL.md` を参照するよう案内されている。

## 変更履歴

- 2026-12-27: 初回登録

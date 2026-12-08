---
name: "UZI-Skill（游资 Skills）"
genre: "finance-quant"
url: "https://github.com/wbh604/UZI-Skill"
repo: "wbh604/UZI-Skill"
license: "MIT"
stars: 7791
language: "Python"
created: "2026-04-16"
updated: "2026-11-23"
forks: 1091
open_issues: 2
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 11
size_kb: 10780
archived: false
flags: ["unverified"]
risk_notes: "評価団の有効性、分析の精度、投資成果、データ源の現在の可用性は独立に確認していない。READMEに記載されたオフラインテストの報告は実銘柄での動作・投資効果の検証ではない。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/ruyi3699/status/2120955034590388279"]
fetched_at: "2026-12-08T09:48:25.824517+00:00"
---

# UZI-Skill（游资 Skills）

## 出来ること

- 公式READMEは、A株・香港株・米国株の個別株深度分析エンジンと説明し、量化初筛、複数の投資流派による評価、22次元データ、HTMLレポート等を紹介している。これらはREADME記載の機能・構成であり、分析精度や投資効果の独立検証ではない。READMEは全無料データ源・APIキー不要とも述べるが、実際のデータ源の可用性は確認していない。

## 目的・背景

- 作者は、複数の情報源を巡って個別株を調べる作業を、情報収集・多角的分析・結論作成の流れとしてAIで支援するために作成したと説明している。

## 依存関係

- READMEのCLI導入例ではPythonの依存関係を `pip install -r requirements.txt` で導入する。必要な外部サービスや各データ源の依存条件の全容は、添付READMEだけでは確定できない。

## 実行条件

- READMEはPython 3.10+を掲げ、CLI例として `python run.py 贵州茅台` を記載する。対応OSの明示は確認できない。Claude Codeではプラグインのマーケットプレイス追加後にインストールし、`/stock-deep-analyzer:analyze-stock <銘柄>` の形式で実行する。READMEは他の複数エージェント向け手順も掲載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add wbh604/UZI-Skill`、続けて `/plugin install stock-deep-analyzer@uzi-skill` を実行し、`/stock-deep-analyzer:analyze-stock 贵州茅台` のように銘柄を指定する。READMEはコマンドに `stock-deep-analyzer:` の名前空間を付けるよう案内している。

## 変更履歴

- 2026-12-08: 初回登録

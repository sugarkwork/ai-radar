---
name: "Chanlun Engine"
genre: "finance-quant"
url: "https://github.com/noahnan-max/Chanlun-Engine"
repo: "noahnan-max/Chanlun-Engine"
license: "Apache-2.0"
stars: 12
language: "JavaScript"
created: "2026-10-20"
updated: "2026-12-27"
forks: 9
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 100
size_kb: 12360
archived: false
flags: ["unverified"]
risk_notes: "投資助言・売買指示・収益保証を行わず、注文執行も許可しないとREADMEに記載。内蔵データは合成データのみ。実際の市場データでの結果や有効性は確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_zheergen/status/2136991035284938840"]
fetched_at: "2026-12-27T06:19:06.976125+00:00"
---

# Chanlun Engine

## 出来ること

- 缠論の包含関係、分型、筆、線段、中枢、6種類の買い・売り候補を段階別に表示し、形成時刻や条件を調べられる。過去の観測時点まで戻すリプレイ、30分・60分・日足・週足の観察、区間套の掘り下げ、MACD面積とDIF極値の比較補助を備える。学習センターには108課のガイド、用語集、入門ガイド、インタラクティブな合成データ事例がある。READMEは構造やシグナルを研究用候補と位置づけ、認定済み売買シグナルとはしていない。

## 目的・背景

- 缠論の計算過程を確認可能にし、同一の計算コアをPython/JSON APIとブラウザー上のPyodide WebAssemblyで共有する研究・教育用プロジェクト。READMEでは、各結果に strict_original=false、prefix_immutability_proven=false、order_authorized=false を明示すると説明している。

## 依存関係

- ローカルのブラウザー版はPython 3.9以上とモダンブラウザーで実行でき、pip/npmのインストールやAPIキーは不要とREADMEに記載。開発用の全検証スイートにはPython 3.11以上とNode.js 24以上が必要。

## 実行条件

- GitHub Pagesのブラウザーワークベンチを開くか、リポジトリを取得して `python3 scripts/serve.py --port 8871`（Windowsは `python scripts/serve.py --port 8871`）でHTTPサーバーを起動し、ブラウザーで開く。`index.html`をfile://で直接開く方法は、READMEによるとブラウザーの制約で動作しない。内蔵の合成データで試すほか、許可を得たOHLCV CSVを読み込める。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Pagesのワークベンチを開くか、Python 3.9以上を用意する。2. リポジトリを取得し、`python3 scripts/serve.py --port 8871`を実行する。3. ブラウザーで開き、内蔵の30分足合成例を表示する。4. 構造レイヤーを切り替えるか、Historical Replayで過去の観測段階を確認する。5. 必要に応じてデータ管理から許可済みOHLCV CSVを読み込む。

## 変更履歴

- 2026-12-27: 初回登録

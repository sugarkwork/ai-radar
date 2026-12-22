---
name: "stocks agent — Risk-Aware Trading Agents"
genre: "finance-quant"
url: "https://github.com/yyexee/stocks-agent"
flags: ["unverified"]
risk_notes: "成績や先読み防止の有効性は作者の説明であり、独立検証は未実施。バックテストは将来の収益を保証しない。実取引の対応ブローカー別条件や手数料は取得済みREADMEの範囲では不明。"
repo: "yyexee/stocks-agent"
stars: 200
forks: 6
open_issues: 1
size_kb: 17679
language: "Python"
created: "2026-12-15"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/linfeng733/status/2134955834539114908"]
fetched_at: "2026-12-21T13:03:37.121872+00:00"
---

# stocks agent — Risk-Aware Trading Agents

## 出来ること

- 市場環境の確認、銘柄スキャン、ニュース照合、戦略のバックテスト、ペーパートレードをCLIやダッシュボードから利用できるとREADMEは説明する。LLMエージェントの比較研究とMCPサーバーにも対応するとされる。

## 目的・背景

- 作者はニュースの公開時刻と価格を分単位で対応させ、注文を次の始値で約定させる研究設計を説明している。2020年、2022年、2026年の固定市場データを用いた比較を想定する。実際の先読み防止性能は未検証。

## 依存関係

- Python 3.10以上。READMEの導入例では dashboard と mcp の追加依存を指定する。独自ニュースを使う場合はニュースAPIキーまたはCSVを利用できると説明されている。

## 実行条件

- READMEの基本手順はアカウントやAPIキー不要とされる。ブローカーキーを使う構成では .env を使用する。Dockerのx86-64・ARM向け手順も掲載されている。研究用の見出しデータには配布制限があり、SEC 8-K、利用者のニュースAPIキー、CSVなどを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では Python 3.10以上の環境で `pip install "git+https://github.com/yyexee/stocks-agent.git[dashboard,mcp]"` を実行し、`riskaware dashboard` を起動する。別端末で `riskaware init` を実行し、`riskaware scan` でシグナルを確認する。研究例は `riskaware research run -s swing_trend --period 2022`。

## 変更履歴

- 2026-12-22: 初回登録

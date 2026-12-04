---
name: "Risk-Aware Trading Agents"
genre: "finance-quant"
url: "https://github.com/jackson-cmd/risk-aware-trading-agents"
repo: "jackson-cmd/risk-aware-trading-agents"
license: "MIT"
stars: 492
language: "Python"
created: "2026-11-12"
updated: "2026-11-26"
forks: 86
open_issues: 0
commits_30d: 63
commit_cadence: "daily"
commits_90d: 63
size_kb: 28437
archived: false
flags: ["unverified"]
risk_notes: "バックテストは戦略の将来成績を示すものではない。READMEではニュースデータの一部は配布されず、再生には利用者が用意するニュースを使うと説明されている。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/_zheergen/status/2126553386581697007"]
fetched_at: "2026-11-28T08:13:53.281187+00:00"
---

# Risk-Aware Trading Agents

## 出来ること

- 米国株向けの売買シグナル分析、バックテスト、ペーパートレード用エージェントを提供する。ニュースを公開時刻に合わせて再生するLLM取引エージェントのベンチマークと、凍結市場データを用いる研究機能もREADMEに記載されている。MCPサーバーも含む。

## 目的・背景

- READMEは、日付単位でニュースと価格を結び付けるバックテストでは、引け後に公開されたニュースを引け値で取引した扱いにしてしまう問題を挙げ、ニュース公開時刻と次の市場始値での注文約定を使うベンチマークを説明している。

## 依存関係

- README記載の導入例はPython 3.10以上。ダッシュボードとMCP機能は `pip install "risk-aware-trading-agents[dashboard,mcp]"` で追加する。

## 実行条件

- クイックスタートではAPIキーなしで実行できる機能が案内されている。ニュース再生には利用者が用意するニュース（無料のSEC 8-K、ニュースAPIキー、またはCSV）を使うとREADMEにある。ブローカー連携やライブ取引の条件はこのREADME抜粋だけでは確認できない。

対応言語: CLI、ダッシュボード、レポート、ドキュメントは英語と中国語に対応するとREADMEが記載。（出典: https://github.com/jackson-cmd/risk-aware-trading-agents）
日本語対応: READMEで明示されるCLI・ダッシュボード・レポート・ドキュメントの対応言語は英語と中国語。日本語対応については記載がなく、この資料だけでは不明。（出典: https://github.com/jackson-cmd/risk-aware-trading-agents）

## 最短手順

- `pip install "risk-aware-trading-agents[dashboard,mcp]"` を実行し、`riskaware dashboard` でUIを起動する。続けて `riskaware init` で初期設定できる。README記載の研究実行例は `riskaware research run -s swing_trend`。

## 変更履歴

- 2026-12-04: 初回登録

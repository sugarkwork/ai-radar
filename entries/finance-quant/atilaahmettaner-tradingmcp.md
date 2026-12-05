---
name: "TradingMCP"
genre: "finance-quant"
url: "https://github.com/atilaahmettaner/tradingmcp"
flags: ["unverified"]
risk_notes: "バックテストの結果や実運用上の有効性は独立検証されていない。READMEの確認用添付はQuick Start途中で切れており、セルフホストの具体的なセットアップ手順や必要な依存関係の全容は確認できない。"
repo: "atilaahmettaner/tradingmcp"
stars: 5370
forks: 1042
open_issues: 9
size_kb: 20168
language: "Python"
created: "2025-08-08"
updated: "2026-12-02"
archived: false
license: "MIT"
commits_30d: 17
commits_90d: 42
commit_cadence: "weekly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2120714449761767840"]
fetched_at: "2026-12-05T05:20:25.458256+00:00"
---

# TradingMCP

## 出来ること

- 公式READMEは、Claude、ChatGPT、Cursor、CopilotなどのMCPクライアント向けに、市場データ、テクニカル分析、バックテスト、オプション分析、ニュースセンチメントを提供すると説明している。対象として株式、ETF、指数、暗号資産、FX、金属を挙げている。作者の説明では、取引の執行や資金管理は行わず、出力は第三者市場データに基づく情報・教育目的の分析で、投資助言ではない。

## 目的・背景

- 作者は、AIアシスタントから市場情報や分析を利用できるようにするオープンソースMCPサーバーとして紹介している。市場データはYahoo FinanceとCoinGecko、ニュースはMarketaux由来とREADMEに記載されている。データの遅延・不正確さ・欠落の可能性や、データ提供元の利用規約を確認する責任についても注意を記載している。

## 依存関係

- READMEの確認できた範囲ではPython 3.10〜3.13のバッジがあり、セルフホスト手順の説明でuvに言及している。Quick Startの後半が添付資料に含まれていないため、依存関係の全容は確認できない。

## 実行条件

- 作者のREADMEによると、セルフホスト版は自分のマシンまたはVPSで実行し、Pythonとuvを用意する想定。ホスト版はMCPクライアントに接続して利用する形で、Claude・Cursor・Grokではサインイン、ChatGPT・Copilotなどではプライベートリンクを使うと説明されている。ホスト版の料金・利用上限はREADME記載であり、今回独立には確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには「pip install」または接続URL追加という案内があるが、添付資料がQuick Start途中で切れており、セルフホストの完全なインストール・起動手順は確認できない。手順として掲載できる範囲は、Pythonとuvを使うセルフホスト方式が示されていることまで。実用・再現性は未確認。

## 変更履歴

- 2026-12-05: 初回登録

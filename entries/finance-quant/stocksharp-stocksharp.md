---
name: "StockSharp (S#)"
genre: "finance-quant"
url: "https://github.com/StockSharp/StockSharp"
repo: "StockSharp/StockSharp"
license: "unknown"
stars: 11295
language: "C#"
created: "2014-12-08"
updated: "2026-12-19"
forks: 2345
open_issues: 1
commits_30d: 48
commit_cadence: "daily"
commits_90d: 100
size_kb: 2078350
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べる「不確実性を測り、市場変化を検知し、バックテストを攻撃的に検証する」仕組みをStockSharpが提供することは、添付READMEでは確認できない。投稿文に列挙された他のツールとの連携や、その効果も未確認。READMEには利用条件の詳細、実行条件、依存関係の記載がない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/imryven/status/2135348582983024951"]
fetched_at: "2026-12-23T03:46:00.084764+00:00"
---

# StockSharp (S#)

## 出来ること

- 公式READMEによると、StockSharpは複数市場で手動または自動のアルゴリズム取引を行うためのプラットフォーム。Designerはマウス操作や組み込みC#エディターで戦略を作成でき、Hydraは市場データの取得・保存・エクスポートを行う。Terminalはチャート表示と取引に対応し、APIはC#で取引戦略を作成するためのライブラリ。

## 目的・背景

- READMEは、暗号資産取引所、株式、先物、オプション、為替などの市場で取引戦略を手動または自動で運用する用途を説明している。予測の不確実性評価やバックテストの堅牢性を検証する機能は、添付READMEからは確認できない。

## 依存関係

- 添付READMEに記載なし。

## 実行条件

- 添付READMEではAPIについてC#ライブラリであり、Visual Studio利用者向けと説明している。その他の実行環境やバージョン要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のC#例では、Connectorを作成し、銘柄を取得して1分足の購読を設定する。足の確定イベントで終値と始値を比較し、上昇なら買い、そうでなければ売りの成行注文を登録する。これはREADME上のコード例であり、実機での動作確認を示すものではない。

## 変更履歴

- 2026-12-23: 初回登録

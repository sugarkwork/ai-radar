---
name: "Polar"
genre: "other"
url: "https://github.com/polarsource/polar"
flags: ["unverified"]
risk_notes: "READMEの機能・効果はプロジェクトの説明に基づく。独立した実機検証は未実施。料金はREADME記載のプランと取引手数料で、追加料金の可能性もREADMEに記載されている。"
repo: "polarsource/polar"
stars: 10600
forks: 849
open_issues: 191
size_kb: 662760
language: "Python"
created: "2023-01-26"
updated: "2027-01-01"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2139055301710229997"]
fetched_at: "2027-01-01T21:17:39.511077+00:00"
---

# Polar

## 出来ること

- 課金基盤として、利用量課金、サブスクリプション、座席数、クレジット、トライアル、割引を組み合わせる機能を提供するとREADMEに記載。トークン、API呼び出し、エージェント実行、GPU秒数、ストレージなどの計測例も挙げている。公開APIとWebhook API、JavaScriptおよびPython SDKが案内されている。

## 目的・背景

- READMEでは、AI関連ソフトウェアがトークン、エージェント実行、計算資源などに課金するための請求基盤として説明されている。Merchant of Recordとして領収書、顧客アカウント、督促、売上税・VATなどを扱うとも説明している。これらはREADME上の説明であり、個別の利用条件や実績はここでは独立確認していない。

## 依存関係

- READMEには開発環境の詳細はDEVELOPMENT.mdを参照するよう記載されている。この資料では具体的な依存関係を確認できない。

## 実行条件

- READMEには公開API、Webhook API、JavaScript SDK（Node.jsおよびブラウザー）、Python SDKの案内がある。各環境の詳細な要件はこの資料では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコーディングエージェント向け手順は、Polar CLIで `polar agent setup` を実行すること。READMEはセットアップ、チェックアウト、Webhook、課金設定、テスト、マイグレーションを扱うエージェントスキルがあると説明し、polarsource/agent-toolkitも案内している。

## 変更履歴

- 2027-01-01: 初回登録

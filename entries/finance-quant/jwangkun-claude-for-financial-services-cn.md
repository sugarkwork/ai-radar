---
name: "claude-for-financial-services-cn"
genre: "finance-quant"
url: "https://github.com/jwangkun/claude-for-financial-services-cn"
repo: "jwangkun/claude-for-financial-services-cn"
license: "Apache-2.0"
stars: 953
language: "Python"
created: "2026-06-07"
updated: "2026-09-14"
forks: 144
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 576
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能やデータ連携の動作は独立検証していない。Wind・iFindの利用料金や契約条件はREADMEの範囲では確定できない。READMEは無料版・個人版・企業版のiFind利用条件を記載しているが、最新条件かは未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2132279402193104955"]
fetched_at: "2026-12-26T20:51:49.047197+00:00"
---

# claude-for-financial-services-cn

## 出来ること

- READMEでは、A株の企業・業界調査、DCF・LBO・三表連動などの財務モデル、ExcelやPPTの作成を支援する63個のSkillsと4個のエージェントを案内している。Wind・iFind・AkShareなどのデータ連携も説明されている。これらはREADME上の機能説明であり、実動作は未検証。

## 目的・背景

- READMEによると、Anthropicの金融サービス向けプロジェクトを中国市場向けに適応し、中国会計準則、国内の業界分類や債券利回り、国内証券会社のレポート形式に対応させることを目的としている。

## 依存関係

- READMEの導入手順ではClaude Codeをnpmでインストールする。データ連携の個別MCPサーバーにはPython依存パッケージをrequirements.txtからインストールする手順があり、Wind・iFindの利用には各APIキーまたは認証トークンが必要と記載されている。AkShareとニュース連携はキー不要とREADMEに記載。

## 実行条件

- READMEにある基本導入手順は、Claude Codeのインストール、プラグインマーケットプレイスの追加、プラグインのインストール。Wind・iFindの接続には認証情報の設定が必要。READMEはiFindの無料版についてstock・bond・indexの基本照会と同時実行数2/s、個人版は同時実行数5/s、企業版は10/sと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) `npm install -g @anthropic-ai/claude-code`、2) `claude plugin marketplace add jwangkun/claude-for-financial-services-cn`、3) `claude plugin install china-finance@claude-for-financial-services-cn`。個別分野だけ導入するコマンドもREADMEに掲載されている。

## 変更履歴

- 2026-12-26: 初回登録

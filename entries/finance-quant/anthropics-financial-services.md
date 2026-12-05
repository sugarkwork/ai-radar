---
name: "Claude for Financial Services"
genre: "finance-quant"
url: "https://github.com/anthropics/financial-services"
flags: ["unverified"]
risk_notes: "投稿にあるsector-overviewの6段階手順、gh skillによるCodexへのインストール方法、およびその対応条件は、添付READMEでは確認できない。投稿記載の手順・互換性・効果は未確認。README記載のClaude向け機能と区別して参照すること。"
repo: "anthropics/financial-services"
stars: 41691
forks: 5819
open_issues: 237
size_kb: 936
language: "Python"
created: "2026-02-23"
updated: "2026-11-30"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/huangcheng943/status/2119966076469719054"]
fetched_at: "2026-12-05T16:18:52.118198+00:00"
---

# Claude for Financial Services

## 出来ること

- 金融サービス業務向けの参照エージェント、スキル、データコネクターを提供する。READMEでは投資銀行業務、株式調査、プライベートエクイティ、ウェルスマネジメントなどのワークフローを挙げている。提供経路はClaude CoworkプラグインとClaude Managed Agents API。

## 目的・背景

- 金融サービス業務のエージェントやスキルの出発点を提供し、利用者が自分の業務に合わせてプロンプト、スキル、コネクターを調整するためのリポジトリ。READMEは出力を専門家が確認する作業草案と位置付け、投資助言や取引執行を行わないとしている。

## 依存関係

- READMEでは、プラグイン利用先としてClaude CoworkまたはClaude Codeを案内している。Managed Agentsのデプロイ例はANTHROPIC_API_KEYとデプロイスクリプトを使用する。データコネクターは別途データ接続を提供する構成。

## 実行条件

- README記載の利用方法はCoworkのプラグイン画面、Claude CodeのプラグインCLI、またはClaude Managed Agents API。リポジトリ内のファイルはMarkdownとJSONで、ビルド工程は不要と記載されている。投稿記載のCodex向け gh skill 手順はREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Code手順では、まず `claude plugin marketplace add anthropics/financial-services` を実行し、次に `claude plugin install equity-research@claude-for-financial-services` など必要なプラグインを追加する。投稿のCodex用インストール手順は別途未確認。

## 変更履歴

- 2026-12-05: 初回登録

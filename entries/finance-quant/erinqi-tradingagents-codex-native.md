---
name: "TradingAgents Codex Native"
genre: "finance-quant"
url: "https://github.com/Erinqi/tradingagents-codex-native"
repo: "Erinqi/tradingagents-codex-native"
license: "Apache-2.0"
stars: 15
language: "Python"
created: "2026-07-12"
updated: "2026-07-12"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 36
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hxsj64/status/2137121598272647622"]
fetched_at: "2026-12-27T10:35:25.382745+00:00"
---

# TradingAgents Codex Native

## 出来ること

- 作者のREADMEによると、現在のCodexタスクのモデルとツールを使い、市場・センチメント・ニュース・ファンダメンタルズ分析、強気・弱気の論点整理、条件付き取引計画、複数視点のリスク審査、5段階評価を含むレポートを作成する。公開データの行情取得、情報源一覧の保存、指定日時点での分析、実行再開、過去の判断記録にも対応すると説明されている。株式では最大13段階の役割を実行し、暗号資産では企業ファンダメンタルズの役割を省略する。作者は、証券会社への接続、取引口座の読み取り、注文実行は行わないと明記している。

## 目的・背景

- 上流のTradingAgentsに着想を得た、独立したCodex向け適応版。READMEでは、上流のLangGraphと外部モデルプロバイダーを使う構成を、現在のCodexタスク内で役割を編成する構成に置き換えたとしている。公式上流版ではなく、Tauric Researchによる公式配布・推奨でもない。研究と意思決定の補助を目的とし、投資助言ではないと作者が説明している。

## 依存関係

- READMEの記載では、補助スクリプトはPython標準ライブラリのみを使用し、第三者Python依存はない。外部の大規模言語モデルAPIキーは不要とされる。公開行情、公告、ニュース等の証拠取得にはネットワーク接続が必要。役割分担でCodexのサブエージェントを使う場合があるが、利用できない場合は役割ごとに順次実行すると説明されている。

## 実行条件

- Codexの個人プラグインとして導入し、デスクトップアプリを再起動した後、新しいタスクで`$run-tradingagents-native`を明示して使う手順がREADMEにある。READMEには、個人用プラグインディレクトリへ配置する方法と、Codexにリポジトリのインストールを依頼する方法が記載されている。公開データ端点の遅延・制限・欠損や銘柄対応、利用中のCodexモデル・联网ツール・サブエージェント利用可否が出力に影響すると作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Codexタスクで`使用 $run-tradingagents-native 分析 NVDA，截至 2026-07-12。运行全部适用角色，使用 SPY 作为基准，生成中文完整报告，并保存到当前工作区的 outputs/NVDA 目录。`のように、Skill、銘柄、基準、対象日、出力言語、保存先を指定する。指定した手順の実行結果や分析精度は、READMEの記載だけでは独立確認されていない。

## 変更履歴

- 2026-12-27: 初回登録

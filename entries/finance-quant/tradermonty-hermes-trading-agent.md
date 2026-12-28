---
name: "TradeMonty Trading Agent for Hermes"
genre: "finance-quant"
url: "https://github.com/tradermonty/hermes-trading-agent"
repo: "tradermonty/hermes-trading-agent"
license: "MIT"
stars: 71
language: "Python"
created: "2026-05-20"
updated: "2026-12-18"
forks: 13
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3402
archived: false
flags: ["unverified"]
risk_notes: "README上の現行リリースは調査・記録・レビュー用途で、注文を発注しない。利益や予測精度の実績を示す根拠は確認できていない。README記載のHermes検証版はprofileがv0.14.0、cron syncがv0.17.0で、cron syncは他バージョンでは明示的な指定がない限り書き込みを拒否する。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130512820752031817"]
fetched_at: "2026-12-28T23:18:22.631312+00:00"
---

# TradeMonty Trading Agent for Hermes

## 出来ること

- READMEでは、Hermes profileとして定時ブリーフ、スラッシュコマンド、記録・レビュー、読み取り専用の口座観察を提供すると説明している。別経路として、MacまたはLinux上でHermesと併用する個人向けWebアプリがあり、リサーチチャット、市場情報、レポートとスキル結果のライブラリ、チャット内容から作成する週次要約を備える。現行リリースはリサーチ、ジャーナリング、リスクレビュー支援で、人間が判断し、注文発注・シグナル配信・隠れた定期ジョブはない。これらはREADMEの説明であり、独立した実績確認ではない。

## 目的・背景

- 個人の米国株トレーダー向けに、リサーチ、候補調査、計画、取引記録とレビューをHermes上で支援するプロジェクト。READMEは共有知識・判断ルール・学習ループを別リポジトリtradermonty/claude-trading-skillsが保持し、本リポジトリが日々実行するエージェントだと説明している。注文の監視・下書きや任意の執行は将来段階として記載されており、現行機能としては扱わない。

## 依存関係

- READMEの手動導入手順では、本リポジトリに加えてtradermonty/claude-trading-skillsをcloneし、CLAUDE_TRADING_SKILLS_REPOに配置先を設定する。直接importされる依存としてjsonschemaとpyyamlを挙げ、Pythonのpipまたはuvでインストールする手順を示す。Hermesとモデル/providerの設定も必要。

## 実行条件

- README記載では、Webアプリは利用者自身のMacまたはLinuxでHermesと併用する個人向けで、ユーザーアカウント機能はない。Hermes profileの検証版はv0.14.0、cron syncはv0.17.0で、後者は他バージョンでは明示指定がない限り書き込みを拒否する。Alpaca観察は任意の読み取り専用キャプチャで、認証情報は別のbroker userに保持する構成。外部データやアカウント接続が常に利用可能とはREADMEも保証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動手順: 1) hermes-agentとtradermonty/claude-trading-skillsをclone。2) CLAUDE_TRADING_SKILLS_REPOを設定。3) make validateとmake testを実行。4) scripts/validate_upstream_index.pyで参照スキルを検証。5) Hermes profile installでtrading-research-assistantを導入。6) Hermesの対応するprovider/modelを設定し、必要なAPI keyを.envに記入。7) jsonschemaとpyyamlを導入してprofile chatを起動し、/pre-market-routine等を使う。コードは実行していない。

## 変更履歴

- 2026-12-28: 初回登録

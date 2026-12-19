---
name: "Hermes Official Plugins"
genre: "agent-framework"
url: "https://github.com/NousResearch/hermes-official-plugins"
repo: "NousResearch/hermes-official-plugins"
license: "MIT"
stars: 971
language: "Python"
created: "2026-10-10"
updated: "2026-12-19"
forks: 319
open_issues: 114
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 36185
archived: false
flags: ["unverified"]
risk_notes: "添付READMEの記載に基づく内容で、個別プラグインの実用性・再現性は未確認。Claude連携は実験的とREADMEに記載。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/dextune/status/2122004200229929092"]
fetched_at: "2026-12-19T14:16:14.228321+00:00"
---

# Hermes Official Plugins

## 出来ること

- READMEでは、Home Assistantプラグインについて、イベントバス上の状態変化への反応、REST API経由のデバイス操作、Home Assistant通知での応答を説明している。また、実験的なClaude Subscription DirectSDKプラグインは、公式Claude Code CLIを介してClaude ProまたはMax契約でHermesのターンを実行し、別のAPIキーやトークン単位の請求を使わないと説明されている。これらはREADMEの説明であり、独立した実測結果ではない。

## 目的・背景

- Hermes Agentのコア機能を保ち、特定製品・ベンダー向け機能を必要に応じて導入するプラグインとして提供する。READMEは、プラグインをカタログ上のレビュー済みコミットに固定し、更新もレビュー後のピンに追従すると説明している。

## 依存関係

- Claude Subscription DirectSDKは公式Claude Code CLIとログイン済みのClaude環境を前提とし、Claude Codeがない場合はインストール案内を出して停止するとREADMEに記載。個別プラグインごとの依存条件はREADME記載の範囲で確認する必要がある。

## 実行条件

- Hermesプラグインカタログから導入する。README記載の例: `hermes plugins search`、`hermes plugins info spotify`、`hermes plugins install spotify`、`hermes plugins update spotify`。Hermes DesktopではCapabilities → Pluginsから同じカタログを利用できる。Claude連携はClaude ProまたはMax契約と公式Claude Code CLIを使用する旨がREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`hermes plugins search`でカタログを検索し、`hermes plugins info <プラグイン名>`で内容と要件、コミットを確認して、`hermes plugins install <プラグイン名>`で導入する。更新時は`hermes plugins update <プラグイン名>`を実行する。

## 変更履歴

- 2026-12-19: 初回登録

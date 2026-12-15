---
name: "Spotify Portal AI Plugins"
genre: "coding-agent"
url: "https://github.com/spotify/portal-ai-plugins"
repo: "spotify/portal-ai-plugins"
license: "Apache-2.0"
stars: 3581
language: "TypeScript"
created: "2026-07-23"
updated: "2026-12-15"
forks: 285
open_issues: 13
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 4
size_kb: 56
archived: false
flags: ["unverified"]
risk_notes: "X投稿の「トークン費用を90%削減」という効果はREADMEで確認できず、独立した実測結果も確認していない。READMEはshuntをClaude Code限定と記載しているが、具体的な設定、対応するワーカーモデル、削減効果の測定条件はこの資料からは不明。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/RoundtableSpace/status/2121615385766330843"]
fetched_at: "2026-12-15T18:20:08.949661+00:00"
---

# Spotify Portal AI Plugins

## 出来ること

- 公式READMEによると、Spotify PortalのClaude Code、Codex、Cursor、pi向けプラグイン。カタログや技術文書の検索、サービス概要の作成、Portal actionsの確認・実行などのワークフローを提供する。任意のshuntプラグインは、Claude Code向けに、I/O負荷の高い作業をPortal CLIのactions registry経由でAiKAの低コストなワーカーモデルへ振り分けると説明されている。X投稿はトークン費用を90%削減したと述べているが、READMEにはその数値や測定条件の説明はない。

## 目的・背景

- Spotify Portalをコーディングエージェントから利用するためのワークフローを提供する。READMEはshuntについて、ファイルの一括読み込みや定型コード生成などのI/O負荷が高い作業を安価なワーカーモデルに委ねる仕組みと説明している。

## 依存関係

- ワークフローはPortal CLIを `npx @spotify/portal-cli <command>` で呼び出す。READMEはsetupで `auth`、`actions`、`owner`、`search`、`service` コマンドを確認すると説明している。

## 実行条件

- README記載の導入先はClaude Code、Codex、Cursor、pi。shuntは「Claude Code only for now」と記載されている。各環境の導入手順は公式READMEを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `claude plugin marketplace add spotify/portal-ai-plugins`、続けて `claude plugin install portal@portal` を実行する。shuntを使う場合は `claude plugin install shunt@portal` を追加し、新しいセッションで `/portal:setup` を実行する。これはREADMEに記載された手順であり、ここでは実用性・再現性を独立確認していない。

## 変更履歴

- 2026-12-15: 初回登録

---
name: "Oh My Hermes"
genre: "coding-agent"
url: "https://github.com/Salomondiei08/oh-my-hermes"
repo: "Salomondiei08/oh-my-hermes"
license: "MIT"
stars: 920
language: "Shell"
created: "2026-05-08"
updated: "2026-11-29"
forks: 78
open_issues: 2
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 10
size_kb: 2109
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2135223849826300078"]
fetched_at: "2026-12-22T17:30:51.887993+00:00"
---

# Oh My Hermes

## 出来ること

- 公式READMEは、Hermes Agent向けに39 skills、7 role definitions、6 workflowsをまとめたworkflow packと説明している。プロダクトの企画から設計、実装、レビュー、デプロイ、監視までを扱う構成。これらはREADMEに記載された機能説明であり、実運用での効果を独立に確認したものではない。

## 目的・背景

- READMEによると、Hermes Agentのmemory、kanban、cron、profiles、subagentsなどの機能を組み合わせ、ideaからmonitoringまでの製品開発ループを構成する。不可逆な判断は利用者が管理する設計として紹介されている。

## 依存関係

- インストーラーにはPython 3.9以上が必要。skill validationにはRubyと標準ライブラリのYAML parserが必要。Hermes Agentの対応バージョンはREADMEのバッジにv0.19+と記載されている。

## 実行条件

- READMEでは、HermesをVPSまたはlaptopで動かし、Telegram、Slack、Discord、WhatsApp経由で利用する構成を説明している。GitHub連携やデプロイ後のproduction URL追加は任意の手順として示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の手順: `git clone https://github.com/Salomondiei08/oh-my-hermes.git`、`cd oh-my-hermes`、`bash install.sh`。続けてHermes botに `set up the CTO loop` と伝える。READMEは、再実行時に変更されていない管理対象ファイルを更新し、カスタムファイルを保持すると説明している。

## 変更履歴

- 2026-12-22: 初回登録

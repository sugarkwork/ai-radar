---
name: "Microsoft Agent Skills"
genre: "coding-agent"
url: "https://github.com/microsoft/skills"
repo: "microsoft/skills"
license: "MIT"
stars: 3369
language: "TypeScript"
created: "2026-01-16"
updated: "2026-12-22"
forks: 397
open_issues: 98
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 82
size_kb: 23448
archived: false
flags: ["unverified"]
risk_notes: "READMEはWork in Progressと記載。全スキルの品質・挙動は個別に確認していない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RealMarvelX/status/2135465994684624936"]
fetched_at: "2026-12-23T03:41:27.601334+00:00"
---

# Microsoft Agent Skills

## 出来ること

- Azure SDKおよびMicrosoft AI Foundry開発向けに、ドメイン別のAgent Skills、カスタムエージェント、AGENTS.mdテンプレート、MCP設定を提供する。READMEではスキルカタログに175件と案内されており、Python、.NET、TypeScript、Java、Rustなどの区分がある。

## 目的・背景

- READMEによると、AIコーディングエージェントがSDK固有のドメイン知識を活用できるよう、必要な活性化コンテキストをスキルとして提供する。すべてのスキルを読み込むと注意が分散しトークンを浪費するため、必要なものを選択するよう推奨している。

## 依存関係

- READMEのクイックスタートは `npx skills add microsoft/skills` を使用する。Node.js/npmのバージョン要件や、各スキルの個別依存関係は添付READMEでは確認できない。

## 実行条件

- READMEの手順では、スキルを選択して対象エージェントのディレクトリへインストールする。GitHub Copilotでは `.github/skills/` が例示されている。複数エージェント利用時はシンボリックリンクを利用できると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリREADME記載のコマンド `npx skills add microsoft/skills` を実行し、ウィザードで必要なスキルを選ぶ。これはREADMEの記載手順であり、この候補の調査では実行確認していない。

## 変更履歴

- 2026-12-23: 初回登録

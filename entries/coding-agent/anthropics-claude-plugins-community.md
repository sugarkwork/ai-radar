---
name: "Claude Plugins — Community"
genre: "coding-agent"
url: "https://github.com/anthropics/claude-plugins-community"
repo: "anthropics/claude-plugins-community"
license: "Apache-2.0"
stars: 5029
language: "JavaScript"
created: "2026-03-20"
updated: "2026-12-16"
forks: 382
open_issues: 794
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 19
size_kb: 72644
archived: false
flags: ["unverified"]
risk_notes: "READMEはこのリポジトリをdeprecatedとし、アーカイブ後に削除予定と記載。導入済みプラグインが読み込めなくなる可能性があり、claude.ai/pluginsから再インストールするよう案内している。投稿文の「Anthropic審査を通過」はREADME上の説明として確認できるが、個々のプラグインの審査内容や品質は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/lucas_flatwhite/status/2125009602706334097"]
fetched_at: "2026-12-27T19:17:08.860654+00:00"
---

# Claude Plugins — Community

## 出来ること

- Claude CoworkとClaude Code向けのコミュニティプラグインを一覧するマーケットプレイスの読み取り専用ミラー。`.claude-plugin/marketplace.json`にインストール可能なコミュニティプラグイン一覧がある。

## 目的・背景

- READMEによると、一覧はAnthropicの内部審査パイプラインから毎晩同期される。投稿者がclaude.ai経由で提出し、自動セキュリティスキャンと配布承認を経たプラグインを掲載するという説明。リポジトリはdeprecatedで、アーカイブ後に削除予定と告知されている。

## 依存関係

- READMEには個々のプラグインの依存関係は記載されていない。

## 実行条件

- Claude Codeでの利用にはClaude CLIが必要。READMEの手順は `claude plugin marketplace add anthropics/claude-plugins-community` の後、`claude plugin install <plugin-name>@claude-community` を実行するもの。Claude Cowork向けの導入先としてclaude.com/pluginsが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは、ターミナルで `claude plugin marketplace add anthropics/claude-plugins-community` を実行し、続けて `claude plugin install <plugin-name>@claude-community` を実行する。READMEは既存インストールが読み込めなくなる可能性を示し、claude.ai/pluginsから再インストールするよう案内している。

## 変更履歴

- 2026-12-27: 初回登録

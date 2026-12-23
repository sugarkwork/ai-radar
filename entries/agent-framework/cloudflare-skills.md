---
name: "Cloudflare Skills"
genre: "agent-framework"
url: "https://github.com/cloudflare/skills"
repo: "cloudflare/skills"
stars: 3765
forks: 398
open_issues: 66
size_kb: 2094
language: "Shell"
created: "2025-12-10"
updated: "2026-12-17"
archived: false
license: "Apache-2.0"
commits_30d: 18
commits_90d: 100
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135644577541300367"]
fetched_at: "2026-12-23T10:49:42.185666+00:00"
---

# Cloudflare Skills

## 出来ること

- Cloudflare Workers、Agents SDK、Durable Objects、Sandbox、各種フレームワークなどの開発に関するガイダンスを提供する。会話に応じて関連スキルを読み込む。プラグインには Cloudflare API と開発者ドキュメントにアクセスするメインの Cloudflare MCP サーバーも含まれる。

## 目的・背景

- Cloudflare 上の開発で、エージェントが用途に合う製品・スキル・公式ドキュメントを参照できるようにする。README は本リポジトリを Agent Skills のコレクションとして説明している。

## 依存関係

- 導入方法に応じて Codex、Claude Code、VS Code、Cursor、npx skills、GitHub CLI の gh skill などを使用する。手動導入では対象エージェントのスキルディレクトリにコピーする。

## 実行条件

- ネイティブプラグインをサポートする環境ではプラグインを利用できる。Agent Skills 標準のみをサポートする環境ではスキルを個別に導入する。VS Code では chat.plugins.enabled の有効化が必要。Codex はインストール後に新しいセッションを開始する。OS の制限は README に明記されていない。ライセンスは Apache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex の場合は以下を実行し、新しい Codex セッションを開始する。

```sh
codex plugin marketplace add cloudflare/skills
codex plugin add cloudflare@cloudflare
```

Agent Skills として導入する場合は README に次の方法がある。

```sh
npx skills add https://github.com/cloudflare/skills
```

## 変更履歴

- 2026-12-23: 初回登録

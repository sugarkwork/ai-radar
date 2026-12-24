---
name: "Official n8n Skills"
genre: "coding-agent"
url: "https://github.com/n8n-io/skills"
repo: "n8n-io/skills"
license: "Apache-2.0"
stars: 684
language: "Shell"
created: "2026-04-20"
updated: "2026-12-24"
forks: 108
open_issues: 29
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 29
size_kb: 630
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はAntigravity用に15個の公式SkillとNode.js実行時依存なし、node .antigravity-plugin/build.mjsなどのコマンドを主張する。READMEもスキル数を15個とするが、内訳は14個の機能スキルと1個のメタスキル。ビルド手順はpnpm build:antigravityであり、Node.js実行時依存なしや投稿のコマンド列はREADMEに記載がなく、これらの主張を確認できない。 READMEのGoogle Antigravity手順は投稿の「15個の公式Skill」「Node.js実行時依存なし」という説明を裏付けていない。READMEは14個の機能スキルと1個のメタスキルを説明し、手順はpnpm build:antigravityとしている。投稿記載のコマンド列と依存の主張は未確認。n8nインスタンスでの実動作も独立検証していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Jonnyhlkw/status/2136054281036091888"]
fetched_at: "2026-12-24T11:49:41.747072+00:00"
---

# Official n8n Skills

## 出来ること

- READMEによると、n8nのインスタンス単位MCPサーバーを介してコーディングエージェントからワークフローの作成・編集、フォルダーやプロジェクトへの整理、n8n Agentsの構築を行える。14個の機能スキル、50以上の参照文書と実例を含む。Antigravity用バンドルには15個のスキルとMCP接続が含まれると説明されている。

## 目的・背景

- n8nチームが作成した公式スキル群で、ワークフローのライフサイクル全体にわたるベストプラクティスやノード別の注意点、判断手順、ワークフローJSON・TypeScript SDKの例をエージェントに提供する。

## 依存関係

- n8nインスタンスが必要。Cloudまたはセルフホストのいずれも可。インスタンス単位MCPサーバーを有効にする必要があり、最低バージョンはn8n 2.2.0。Antigravity用バンドルのビルドにはREADME記載のpnpm build:antigravityを使う。

## 実行条件

- Antigravityではリポジトリをビルドしてdist/antigravity/をインストールし、再起動後にプラグインを有効化してMCP接続を認証する。READMEはネイティブOAuthを案内している。投稿にある個別のclone・nodeコマンド・agyコマンド列とNode.js実行時依存なしの主張はREADMEで確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリを取得し、READMEのGoogle Antigravity手順に従ってpnpm build:antigravityを実行、生成されたdist/antigravity/をインストールする。Antigravityを再起動してプラグインを有効化し、n8nインスタンス単位MCPサーバーへOAuth認証する。

## 変更履歴

- 2026-12-24: 初回登録

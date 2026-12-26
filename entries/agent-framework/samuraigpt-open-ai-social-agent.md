---
name: "AI Social Agent"
genre: "agent-framework"
url: "https://github.com/SamurAIGPT/open-ai-social-agent"
repo: "SamurAIGPT/open-ai-social-agent"
license: "MIT"
stars: 4
language: "unknown"
created: "2026-08-26"
updated: "2026-09-29"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 65
archived: false
flags: ["unverified"]
risk_notes: "README上で多くの機能はBlueprintまたは本番未確認とされています。`social.read_posts` は本番未配備、Creator Discovery関連タスクも本番稼働未確認です。公開・予約投稿は接続アカウントとプロバイダーの利用可否に依存します。実運用での動作は独立確認していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:43:43.010580+00:00"
---

# AI Social Agent

## 出来ること

- ソーシャル投稿の公開・予約、アカウント一覧や予約投稿の管理、限定範囲の投稿検索・取得、クリエイター検索関連の手順をまとめています。対応先としてYouTube、TikTok、Instagram、Facebook、LinkedIn、X、Threads、Pinterestなどが記載されています。READMEは、ソーシャルリスニング、Creator Discovery、Trend Discovery、Platform Researchの多くをBlueprintとし、`social.read_posts`は本番未配備、Creator Discovery関連タスクも本番稼働未確認と説明しています。

## 目的・背景

- ブランドや話題の言及把握、クリエイター候補の発見、投稿内容の各プラットフォーム向け調整、ニッチ分野のトレンド把握を、エージェント手順とMuapi連携で支援することを目的としています。

## 依存関係

- Muapi接続をホスト側の安全な設定で構成します。利用する機能に応じて、ホスト/Muapi OAuth経由のソーシャルアカウント接続が必要です。

## 実行条件

- ホスト型エージェント、MCPクライアント、カスタムLLMアプリなどで、対象sub-agentの`SKILL.md`を読み込むか手順に従います。Muapiの接続、認証情報、アカウント権限および各プロバイダーの稼働状況により利用可能な機能が変わります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEには日本語を機能の入力・出力対応言語として明示する記述がなく、対応状況は不明です。（出典: https://github.com/SamurAIGPT/open-ai-social-agent）

## 最短手順

- 1. ホストアシスタントの安全な設定でMuapi接続を構成する。
2. 投稿が必要な場合は、ホスト/Muapi OAuthフローで対象プラットフォームのアカウントを接続する。
3. `AGENTS.md`を読み、使いたいsub-agentの`SKILL.md`をエージェント実行環境に読み込ませるか、記載手順に従う。
4. 公開・予約投稿では、プラットフォームごとの下書きを人が明示的に承認してから実行する。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "Social Media Skills"
genre: "coding-agent"
url: "https://github.com/blacktwist/social-media-skills"
repo: "blacktwist/social-media-skills"
license: "MIT"
stars: 694
language: "Shell"
created: "2026-03-20"
updated: "2026-11-05"
forks: 112
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 346
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/mintzdev/status/2119825945460678913"]
fetched_at: "2026-12-01T11:40:41.179316+00:00"
---

# Social Media Skills

## 出来ること

- READMEによると、SNSコンテンツ戦略、投稿・スレッド・カルーセル・キャプションの作成、既存コンテンツの再構成、投稿やアカウント指標の分析、改善提案などを行うスキル群です。LinkedIn、Twitter/X、Threads、Bluesky向けのテキスト中心機能と、Facebook、Instagram、TikTok、Pinterest向けのキャプション機能が記載されています。

## 目的・背景

- プラットフォームごとの形式や利用者に合わせて、SNSコンテンツの企画・作成・分析を支援するためのAIエージェントスキル集です。READMEでは、BlackTwist MCPが利用できない場合は、コンテンツ生成と手動投稿向けの案内を行うアドバイザリーモードに切り替わると説明されています。

## 依存関係

- README記載の導入方法は、npx skills、git cloneしてskillsフォルダーをコピー、Git submodule、フォークして利用、Claude Code CoworkへのスキルZIP追加、またはSkillKitです。BlackTwist MCPは推奨連携先として記載されていますが、利用しない場合はアドバイザリーモードにフォールバックするとされています。

## 実行条件

- READMEは.skillsを.agents/skills/へインストールし、Claude Code互換のため.claude/skills/へシンボリックリンクすると説明しています。投稿の公開・予約や分析データ取得などの連携機能はBlackTwist MCP接続時の機能として記載され、未接続時は手動運用向けのアドバイスになります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README推奨のCLI導入は `npx skills add blacktwist/social-media-skills` です。特定スキルだけを導入する例として `npx skills add blacktwist/social-media-skills --skill post-writer-sms hook-writer-sms`、一覧表示には `npx skills add blacktwist/social-media-skills --list` が示されています。

## 変更履歴

- 2026-12-04: 初回登録

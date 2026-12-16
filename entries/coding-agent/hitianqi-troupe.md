---
name: "troupe"
genre: "coding-agent"
url: "https://github.com/hitianqi/troupe"
repo: "hitianqi/troupe"
license: "MIT"
stars: 145
language: "TypeScript"
created: "2026-10-24"
updated: "2026-11-13"
forks: 26
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 37037
archived: false
flags: ["unverified"]
risk_notes: "投稿の「零配置」「越界自动打回」「重叠范围强制串行」「评审有限轮」などの表現はREADMEで同じ仕様として確認できません。READMEに記載された内容を掲載し、投稿者の説明と区別してください。記載された手順・機能の実用性は独立検証していません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/NFT_Chen/status/2121675809270419845"]
fetched_at: "2026-12-16T01:42:52.132132+00:00"
---

# troupe

## 出来ること

- Claude CodeやCodexのセッションをtmux上で編成し、エージェントごとの作業状況をパネルで確認できます。計画の承認後に各役割を振り分け、役割ごとにgit worktreeとブランチを使います。依存する作業は順番に進め、ブランチのレビュー後にオーケストレーターがミッションブランチへマージします。PRの作成とマージは利用者の承認を待ちます。

## 目的・背景

- 複数エージェントの作業計画、役割分担、進捗確認、レビューを一つのワークフローで扱うCLIです。計画の修正・承認や、エージェントの端末への介入ができます。

## 依存関係

- READMEにはTypeScript、tmux、gitを使用し、runtime npm dependenciesはないと記載されています。

## 実行条件

- macOS、Linux、またはWSL2、tmux、Node.js 20以上、gitが必要です。Claude Codeおよび/またはCodexをインストールしてサインインしておく必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install -g troupe-cli` を実行し、続けて `troupe setup` を実行します。変更対象リポジトリ内のtmuxでClaude CodeまたはCodexを開き、「Run a troupe mission: [タスク]」の形式で依頼します。表示された計画を確認し、`a`で承認します。READMEには `troupe up -m <mission>` でオーケストレーターとパネルを起動する方法も記載されています。

## 変更履歴

- 2026-12-16: 初回登録

---
name: "Brainmaxxing"
genre: "coding-agent"
url: "https://github.com/poteto/brainmaxxing"
repo: "poteto/brainmaxxing"
license: "MIT"
stars: 580
language: "Python"
created: "2026-02-27"
updated: "2026-02-27"
forks: 35
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 126
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・導入方法は作者の説明に基づき、独立した動作確認はしていません。更新日は2026-02-27で、直近90日間のコミットは0件です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AKhomssi/status/2136439818020077639"]
fetched_at: "2026-12-26T04:10:46.186721+00:00"
---

# Brainmaxxing

## 出来ること

- Claude Codeがセッション開始時に読み、学んだことを書き足す永続メモリとしてMarkdown vaultを使います。Obsidian vaultとして内容を閲覧できます。会話から記憶事項を保存する`/reflect`、記録を見直してskillsを改善・整理する`/meditate`、過去の会話履歴からパターンを探す`/ruminate`、原則に沿って作業計画を作る`/plan`、コード変更や計画をレビューする`/review`を含みます。READMEは、起動時のbrain index注入とファイル変更時のindex再構築を行うhooksも説明しています。

## 目的・背景

- 作者は、エージェントがセッションをまたいで学習内容を保持できるよう、Markdown vaultをプロジェクト内に置く仕組みとして説明しています。スターター内容として16のengineering principlesとskillsを同梱するとREADMEに記載されています。

## 依存関係

- READMEはClaude Codeを対象として説明し、Obsidian vaultとしても閲覧できるとしています。その他の依存関係はREADMEに記載されていません。

## 実行条件

- READMEに記載された導入手順は、プロジェクトルートへ`brain/`をコピーし、`.agents/skills/`と`.claude/hooks/`を配置、hook設定を`.claude/settings.json`へ統合し、brainの指示をプロジェクトの`CLAUDE.md`へ追記するものです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、Claude Codeに「Install brainmaxxing from https://github.com/poteto/brainmaxxing into this project.」と伝えて導入します。導入後は、まずセッション終了時や訂正後に`/reflect`を実行する使い方がREADMEで案内されています。

## 変更履歴

- 2026-12-26: 初回登録

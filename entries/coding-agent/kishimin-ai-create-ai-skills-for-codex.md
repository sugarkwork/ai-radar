---
name: "ai-skills-for-codex"
genre: "coding-agent"
url: "https://github.com/kishimin-ai-create/ai-skills-for-codex"
repo: "kishimin-ai-create/ai-skills-for-codex"
license: "unknown"
stars: 0
language: "Python"
created: "2026-07-14"
updated: "2026-12-21"
forks: 0
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 2200
archived: false
flags: ["unverified"]
risk_notes: "READMEにリポジトリのライセンス表記はありません。添付のGitHub API情報でもライセンスはunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/twryunosuke/status/2138977094893961529"]
fetched_at: "2027-01-01T21:55:58.298393+00:00"
---

# ai-skills-for-codex

## 出来ること

- 開発、テスト、ドキュメント、セキュリティ、リポジトリ運用などに使う再利用可能なエージェントSkillを、Git管理のコレクションとして提供します。SkillごとにSKILL.mdを入口とし、必要に応じてagents/openai.yaml、references、scripts、assetsを含められます。

## 目的・背景

- Skillの定義や補助ファイルをまとめて管理し、個別Skillの手順と制約を確認してから利用できるようにする構成です。

## 依存関係

- リポジトリ全体の依存マニフェストやロックファイルはなく、実行要件は各Skillとそのスクリプトごとに定義されます。Gitが必要です。README記載の同期スクリプトを使うにはPowerShellも必要です。

## 実行条件

- READMEはMarkdown、YAML、PowerShell、Python、POSIX shellを技術スタックとして挙げていますが、各ツールのバージョンは固定されていません。リポジトリ全体のインストールやビルドは不要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gitでリポジトリをcloneし、利用するSkillのSKILL.mdを読んでから、対応クライアントでSkill名を指定します。Claude Skillsとの同期を試す場合は、README記載のsync-user-skillsスクリプトを-WhatIf付きで実行してプレビューできます。

## 変更履歴

- 2027-01-01: 初回登録

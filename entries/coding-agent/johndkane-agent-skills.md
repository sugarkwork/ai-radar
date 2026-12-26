---
name: "Agent Skills（twitter-following-audit などのエージェント向けスキル集）"
genre: "coding-agent"
url: "https://github.com/johndkane/agent-skills"
repo: "johndkane/agent-skills"
license: "MIT"
stars: 1
language: "PowerShell"
created: "2026-11-20"
updated: "2026-12-06"
forks: 0
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 53
size_kb: 854
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認できたリポジトリ内容と投稿者の説明に基づく登録。個別のスキル手順本文や実行動作はこの入力資料から確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/JohnDoritosKane/status/2124349802762957096"]
fetched_at: "2026-12-26T18:50:20.009959+00:00"
---

# Agent Skills（twitter-following-audit などのエージェント向けスキル集）

## 出来ること

- READMEによると、`twitter-following-audit` はフォロー中のアカウントを確認し、keep・unfollow・mute・後日再確認のいずれかを提案する。keepを既定とし、ほかの提案には日付付きの根拠を添える。アカウントに対する操作は利用者が決める。

## 目的・背景

- フォロー中のアカウントとの関心のずれや、静かなアカウント、関心の変化を見直すためのスキルとしてREADMEに紹介されている。ボット、詐欺、なりすましの疑いは別に根拠を示してフラグする説明がある。

## 依存関係

- READMEは、スキルを利用者のAIアシスタントが読み込む指示フォルダーとして説明している。個別スキルの依存関係は添付READMEから確認できない。

## 実行条件

- READMEはClaude Code/Cowork、GitHub Copilot、OpenCode、Codex、Cursor、Gemini CLIで使うスキル集として記載している。個別スキルの実行条件やXへのアクセス方法は添付READMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するAIアシスタントにリポジトリを指定し、`twitter-following-audit` を使うよう依頼する。READMEはスキルのフォルダー全体をアプリが参照するディレクトリへコピーする方法を案内している。

## 変更履歴

- 2026-12-26: 初回登録

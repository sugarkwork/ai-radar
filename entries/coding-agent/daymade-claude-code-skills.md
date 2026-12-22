---
name: "Claude Code Skills Marketplace"
genre: "coding-agent"
url: "https://github.com/daymade/claude-code-skills"
flags: ["unverified"]
risk_notes: "投稿の121スキルという件数は添付READMEでは確認できない。Muse上での利用条件は不明。実用性・再現性は未確認。"
repo: "daymade/claude-code-skills"
stars: 1576
forks: 244
open_issues: 0
size_kb: 48040
language: "Python"
created: "2025-10-22"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/oda_nobunaga10/status/2121952108698325135"]
fetched_at: "2026-12-21T11:22:12.220912+00:00"
---

# Claude Code Skills Marketplace

## 出来ること

- READMEによると、開発・調査・コンテンツ制作などのClaude Code向けスキルを提供する。skill-creatorはスキルの作成、検証、配布用パッケージ化を支援する。文書処理などは複数スキルをまとめたプラグインとして導入できる。

## 目的・背景

- Claude Codeに用途別の作業手順を追加するためのマーケットプレイス。作者はskill-creatorをAnthropic公式版のフォークと説明している。

## 依存関係

- READMEはClaude Code 2.0.13以降をバッジで提示。個別スキルの追加依存関係は添付READMEでは確定できない。

## 実行条件

- Claude Code内またはターミナルのclaude pluginコマンドから導入する。READMEではmacOS/LinuxとWindows PowerShell向けのインストールコマンドも案内している。Museでの動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add daymade/claude-code-skills` を実行し、Browse and install pluginsから対象を選ぶ。ターミナルでは `claude plugin marketplace add https://github.com/daymade/claude-code-skills` に続けて `claude plugin install daymade-skill@daymade-skills` を実行する。導入後はスキルの作成・検証・パッケージ化をClaude Codeに依頼できる。

## 変更履歴

- 2026-12-22: 初回登録

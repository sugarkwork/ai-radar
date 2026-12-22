---
name: "pi-skills"
genre: "coding-agent"
url: "https://github.com/badlogic/pi-skills"
repo: "badlogic/pi-skills"
stars: 2707
forks: 216
open_issues: 33
size_kb: 62
language: "JavaScript"
created: "2025-12-12"
updated: "2026-06-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134906930493624721"]
fetched_at: "2026-12-21T16:49:48.065217+00:00"
---

# pi-skills

## 出来ること

- Pi coding agent向けスキル集。READMEではClaude Code、Codex CLI、Amp、Droidとの互換性も記載されています。

## 目的・背景

- 各種コーディングエージェントで利用するスキルをまとめたリポジトリです。

## 依存関係

- スキルごとの追加要件として、READMEはBrave Search・browser-tools・youtube-transcriptにNode.js、transcribeにcurlとGroq APIキー、vscodeにPATH上のVS Code `code` CLIを挙げています。

## 実行条件

- READMEに記載された導入先はPi coding agent、Codex CLI、Amp、Droid、Claude Codeです。Claude Codeでは各スキルフォルダをskillsディレクトリ直下に置く必要があると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex CLIでは `git clone https://github.com/badlogic/pi-skills ~/.codex/skills/pi-skills` を実行します。Pi coding agentではユーザー単位なら `git clone https://github.com/badlogic/pi-skills ~/.pi/agent/skills/pi-skills`、プロジェクト単位なら `git clone https://github.com/badlogic/pi-skills .pi/skills/pi-skills` とREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録

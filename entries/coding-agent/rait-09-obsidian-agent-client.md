---
name: "Agent Client Plugin for Obsidian"
genre: "coding-agent"
url: "https://github.com/RAIT-09/obsidian-agent-client"
repo: "RAIT-09/obsidian-agent-client"
license: "Apache-2.0"
stars: 2514
language: "TypeScript"
created: "2025-09-18"
updated: "2026-12-15"
forks: 234
open_issues: 62
commits_30d: 29
commit_cadence: "daily"
commits_90d: 72
size_kb: 9841
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122595871866999122"]
fetched_at: "2026-12-22T16:46:37.960111+00:00"
---

# Agent Client Plugin for Obsidian

## 出来ること

- Obsidian内でClaude Code、Codex、Gemini CLIなどのACP対応エージェントとチャットし、`@`でノートを参照してエージェントに読ませたり編集させたりできる。ノート内リンクの文脈共有、MCPサーバーやAgent Skills、スラッシュコマンド、ファイル添付、セッション履歴、ターミナル出力表示にも対応するとREADMEに記載されている。

## 目的・背景

- Obsidianのノートやプロジェクトを、エージェントとのチャットから扱うためのデスクトップ専用プラグイン。Agent Client Protocol（ACP）を基盤としている。

## 依存関係

- Obsidianと、別途インストール・認証したローカルエージェントが必要。プラグインはエージェントを子プロセスとして起動する。READMEは開発手順として`npm install`を記載しているが、利用時のNode.jsなどのバージョン要件は記載されていない。

## 実行条件

- READMEによるとデスクトップ専用。エージェントはターミナルと同等のシステムアクセス権を持ち、エージェントの許可要求はプラグイン上で承認・拒否できる。Auto-allowは初期状態で無効。ノートの読み書きはObsidianのvault API経由とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Obsidianの「Settings → Community Plugins → Browse」を開き、「Agent Client」を検索してInstall、Enableする。2. 使用するエージェントをインストールして認証する。3. 「Settings → Agent Client」でエージェントのパスを確認する（READMEではAuto-detectが通常検出すると説明）。4. リボンのロボットアイコンをクリックしてチャットを開始する。

## 変更履歴

- 2026-12-22: 初回登録

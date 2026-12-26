---
name: "owlr"
genre: "coding-agent"
url: "https://github.com/JJordan0C/owlr-ai"
repo: "JJordan0C/owlr-ai"
stars: 1254
forks: 53
open_issues: 19
size_kb: 16751
language: "Rust"
created: "2026-12-07"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 89
commits_90d: 89
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TheArthiAI/status/2133076481547112671"]
fetched_at: "2026-12-26T04:40:03.729329+00:00"
---

# owlr

## 出来ること

- Claude Code、Codex、Geminiの作業をエディター上で追跡し、ファイルの読み書きを表示・再生する。リポジトリの構造マップ、エージェントが触れた箇所の表示、プロンプトごとの構造差分レビュー、可視ターミナルでのエージェントコマンド実行を提供するとREADMEに記載。

## 目的・背景

- エージェントがエディターで何をしているかを可視化し、リポジトリの構造と変更内容を把握するためのツール。機能や効果の説明は公式READMEの記述に基づく。

## 依存関係

- VS Code MarketplaceまたはOpen VSXから拡張機能を導入し、セットアップ時にowlr CLIと選択したエージェント向けのhooks・skillを設定する手順が示されている。

## 実行条件

- README記載の対応環境はmacOS（Apple Silicon・Intel）、Linux（x64・ARM64・ARMv7・Alpine）、Windows x64。エディターはVS Code、Cursor、Antigravity IDEに加え、Open VSX経由でWindsurfとVSCodium。スタンドアロンのターミナル機能にはWindows Terminalが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. VS Code MarketplaceまたはOpen VSXからOwlr AIをインストールする。2. 信頼済みプロジェクトを開き、「Install & Set Up Agents」を選び、CLI導入と`owlr init`を実行する。3. 「Owlr AI: Scan Project」からCodex、Claude Code、Geminiのいずれかを選んで初回スキャンする。初回スキャンはエージェントに技術や規約の確認を依頼し、トークンを多く使う場合があるため、開始前に「Review input」を確認する。4. ステータスバーで「Auto」を選び、マップを開いてLive Impactを有効にする。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "CC Safety Net"
genre: "coding-agent"
url: "https://github.com/kenryu42/cc-safety-net"
repo: "kenryu42/cc-safety-net"
stars: 2302
forks: 108
open_issues: 7
size_kb: 71280
language: "TypeScript"
created: "2025-12-25"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2137081187612954764"]
fetched_at: "2026-12-27T17:04:17.864623+00:00"
---

# CC Safety Net

## 出来ること

- 公式READMEによると、コマンドの実行前に破壊的な操作やSSH鍵・`.env`などの秘密情報へのアクセスを検査して遮断します。コマンドの実際の動作を解析するため、コマンドをラップしたりフラグの順序を変えたりしても隠せないと説明されています。設定ファイルが壊れている場合は、安全な既定値にフォールバックするとしています。READMEは、プロセス隔離、ファイルシステム権限の設定、ネットワーク送信の監視を行うサンドボックスではないと明記しています。

## 目的・背景

- コーディングエージェントがコマンドを実行したりファイルを開いたりする前に、その操作内容を確認し、危険な操作を止めるためのツールです。

## 依存関係

- READMEに依存関係の記載はありません。

## 実行条件

- READMEはWindows、macOS、Linuxに対応すると記載しています。対応エージェントとしてAmp Code、Antigravity CLI、Claude Code、Codex、Cursor、DeepSeek Harness、Devin CLI、Factory Droid、Gemini CLI、GitHub Copilot CLI、Grok Build、Hermes Agent、Kimi Code、OpenClaw、OpenCode、Pi、Qwen Code、VS Code（Copilot agent）を列挙しています。個別の導入条件はREADMEからリンクされた公式ドキュメントを参照してください。

対応言語: READMEの表示言語リンクとしてEnglish、简体中文、日本語を確認。これはドキュメントの言語であり、製品機能の対応言語を示すものではない。（出典: https://github.com/kenryu42/cc-safety-net）
日本語対応: 日本語の公式ドキュメントへのリンクあり。製品機能における自然言語の日本語対応はREADMEから確認できない。（出典: https://github.com/kenryu42/cc-safety-net）

## 最短手順

- READMEは詳細なインストール手順を掲載せず、導入・設定・参照資料・ガイド・セキュリティモデルを公式ドキュメントに案内しています。対応エージェントごとの手順は https://ccsafetynet.com/docs を参照してください。

## 変更履歴

- 2026-12-27: 初回登録

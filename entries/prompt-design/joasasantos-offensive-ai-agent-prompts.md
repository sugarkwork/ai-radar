---
name: "Offensive AI Agent Prompts"
genre: "prompt-design"
url: "https://github.com/JoasASantos/Offensive-AI-Agent-Prompts"
repo: "JoasASantos/Offensive-AI-Agent-Prompts"
license: "unknown"
stars: 336
language: "Shell"
created: "2025-12-13"
updated: "2026-12-20"
forks: 76
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 90
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは確認できていない。READMEの記載に基づく紹介であり、各プロンプトやSkillsの内容、実用性、再現性は独立確認していない。READMEは利用対象を許可済みのテストに限定している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/CY160909/status/2134955640791404609"]
fetched_at: "2026-12-21T19:45:57.007500+00:00"
---

# Offensive AI Agent Prompts

## 出来ること

- READMEでは、セキュリティ分野別のプロンプト、8種類のインストール可能なSkills、Claude Codeとopencode向けのMCP設定を提供すると説明している。対象分野としてWeb/API、Active Directory、クラウド、リバースエンジニアリング、SOCなどを挙げている。

## 目的・背景

- AIコーディングエージェントを、許可済みのセキュリティテストや防御的調査で利用するためのプロンプト・Skills・MCP設定集。READMEは無許可アクセスを違法とし、明示的な書面承認の取得を利用者の責任としている。

## 依存関係

- READMEにはClaude Code、Claude Desktop、Gemini CLI、ChatGPT、DeepSeek、Cursor、Copilot、opencodeなどが利用例として記載されている。MCP設定の対象としてClaude Codeとopencodeを記載。個別ツールの詳細な依存関係は確認できていない。

## 実行条件

- READMEはLinux、macOS、Windows向けのインストーラーを案内し、Kali Linuxなどのペンテスト環境での利用を説明している。手動導入ではSkillsのコピー、MCP利用ではクライアント設定へのサーバー項目の追加と必要な環境変数の設定を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) カタログから対象業務に合うプロンプトを選ぶ。2) AIエージェントに貼り付け、対象・範囲・認証情報などのプレースホルダーを埋める。3) 繰り返し使う場合は対応するSkillをインストールする。4) ツール自動化には対応するMCPサーバーを設定する。インストーラー例はLinux/macOS/WSLの`./install.sh`、Windows PowerShellの`./install.ps1 -All -WithMCP`。

## 変更履歴

- 2026-12-22: 初回登録

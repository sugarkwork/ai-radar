---
name: "AstrBot"
genre: "agent-framework"
url: "https://github.com/AstrBotDevs/AstrBot"
repo: "AstrBotDevs/AstrBot"
flags: ["unverified"]
risk_notes: "投稿が述べるOpenClawの代替という位置づけ、MCP接続、RAG、Agentによるタスク実行は、提供されたREADMEでは確認できない。投稿中のLINE・Telegram・Discord・Slack・Feishu対応やOllama対応はREADMEにも記載があるが、GPT・Claude・Gemini・DeepSeekの対応はREADME記載のサービス名に合わせて扱う。料金・API利用条件はREADMEに記載がなく不明。"
stars: 49036
forks: 3933
open_issues: 1420
size_kb: 97173
language: "Python"
created: "2022-12-08"
updated: "2026-12-31"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/awe0_io/status/2125978386803876277"]
fetched_at: "2026-12-31T09:27:08.734959+00:00"
---

# AstrBot

## 出来ること

- 公式READMEによると、各種メッセージングアプリ向けにボットを作成・導入し、AIモデルを接続してプラグインで拡張できる。対応先としてQQ、WeChat、Feishu、DingTalk、Telegram、Slack、Discord、LINEなどを列挙。モデルサービスにはOpenAIおよび互換サービス、Anthropic、Google Gemini、DeepSeek、Ollama（セルフホスト）などを掲載している。

## 目的・背景

- チャットアプリ上で使うAIエージェント用ボットを作成・導入するためのオープンソースプラットフォームとしてREADMEで紹介されている。

## 依存関係

- READMEはPython 3.12以降を示し、開発環境ではuvによる依存管理とruffによる整形・lintを案内している。通常利用時の依存関係の全容はREADME抜粋からは確認できない。

## 実行条件

- README記載のワンクリック導入手順はmacOS、Linux、Windows WSL向けにシェルコマンド、Windows向けにPowerShellコマンドを案内。Docker導入も公式ドキュメントへ案内している。Python 3.12以降のバッジ記載あり。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS・Linux・Windows WSLではREADME掲載の `curl -fsSL https://docs.astrbot.app/install.sh | bash` を実行する。WindowsではPowerShellで `irm https://docs.astrbot.app/install.ps1 | iex` を実行する。READMEはアップグレード時に `uv tool upgrade astrbot --python 3.12` を案内している。

## 変更履歴

- 2026-12-31: 初回登録

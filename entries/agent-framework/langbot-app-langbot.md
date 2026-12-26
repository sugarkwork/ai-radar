---
name: "LangBot"
genre: "agent-framework"
url: "https://github.com/langbot-app/LangBot"
repo: "langbot-app/LangBot"
license: "Apache-2.0"
stars: 27200
language: "Python"
created: "2022-12-07"
updated: "2026-12-26"
forks: 2568
open_issues: 122
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 199408
archived: false
flags: ["unverified"]
risk_notes: "READMEの提示内容が途中で終わっているため、依存関係や実行条件の全容は確認できていない。投稿にある「一行コマンドで自托管」について、READMEはmacOS/LinuxおよびWindows向けインストールコマンドを示すが、実行や独立検証はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2132754534204354929"]
fetched_at: "2026-12-26T10:24:19.054880+00:00"
---

# LangBot

## 出来ること

- READMEによると、複数のチャットアプリにAIアシスタントを接続し、コミュニティ文書を使った質問対応、社内文書の検索や会話の要約、FAQ・製品案内を使った顧客対応、定期リマインダーやイベント受付、アラート転送などを構成できる。既存のDify、Coze、n8n、LangflowアプリやMCPツールとの接続も案内されている。対応プラットフォームは公式管理とコミュニティ管理に分かれ、コミュニティ管理アダプターは公式テスト対象外とREADMEに記載。

## 目的・背景

- チャット内でAIアシスタントを動かし、コミュニティ運営やチームの定型作業、顧客からの質問対応を支援するためのプロジェクト。

## 依存関係

- 提示されたREADME抜粋では、依存関係の全容は確認できない。

## 実行条件

- READMEはLangBot Cloud、macOS/Windows向けデスクトップアプリ（ベータ）、macOS/Linux向けインストーラー、Windows PowerShell向けインストーラー、Docker Composeによる起動方法を案内している。デスクトップアプリはコンピューターの稼働中のみ動作すると記載。

対応言語: READMEには英語、中国語（簡体字・繁体字）、日本語、スペイン語、フランス語、韓国語、ロシア語、ベトナム語、トルコ語、ポルトガル語、ヒンディー語、アラビア語のREADME版へのリンクがある。これはREADMEの翻訳言語を示し、AI機能の入出力対応言語を確定する情報ではない。（出典: https://github.com/langbot-app/LangBot）
日本語対応: READMEの日本語版がリンクされている。AI機能の日本語入出力対応については提示READMEから確認できない。（出典: https://github.com/langbot-app/LangBot）

## 最短手順

- README記載のmacOS/Linux向け手順は `curl -fsSL https://langbot.app/install.sh | bash`。Windows PowerShell向けは `irm https://langbot.app/install.ps1 | iex`。Docker Composeではリポジトリをcloneし、`docker`ディレクトリで `docker compose --profile default up -d` を実行する。これらはREADME掲載手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録

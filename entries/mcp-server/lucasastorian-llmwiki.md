---
name: "LLM Wiki"
genre: "mcp-server"
url: "https://github.com/lucasastorian/llmwiki"
flags: ["unverified"]
risk_notes: "unverified。機能と効果は作者のREADMEに基づく。日本語の対応範囲は不明。Word・PowerPointの抽出にはLibreOfficeが必要。"
repo: "lucasastorian/llmwiki"
stars: 1846
forks: 254
open_issues: 31
size_kb: 9795
language: "Python"
created: "2026-04-04"
updated: "2026-11-10"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 16
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2133995461191008520"]
fetched_at: "2026-12-23T12:48:25.809993+00:00"
---

# LLM Wiki

## 出来ること

- READMEによれば、文書やWebクリップを索引化し、MarkdownのWikiを作成・更新できる。MCP経由でClaudeやCodexなどと接続でき、Web画面で出典、ページ間リンク、概念のグラフを閲覧できる。

## 目的・背景

- Andrej KarpathyのLLM Wiki構想に着想を得た、継続的に更新する知識基盤。作者はClaude Routineなどの定期実行で新しい資料を既存ページに反映する運用を説明している。

## 依存関係

- Python 3.11以上、Node.js 20以上。Office文書の抽出にはLibreOfficeが必要。PDF OCRのオプションとしてMISTRAL_API_KEYを指定できる。

## 実行条件

- ローカルAPIは127.0.0.1のみで待ち受ける。文書フォルダーはリポジトリ外に置き、生成ページと索引をそのフォルダー内に保存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、Python仮想環境で `pip install -r api/requirements.txt -r mcp/requirements.txt` を実行。web内で `npm install` を実行する。`python llmwiki open C:\Users\you\research` で起動し、`python llmwiki mcp-config C:\Users\you\research` の出力をClaudeの設定に追加する。Claudeにガイドを読んで資料を取り込むよう指示する。自動更新にはREADMEのプロンプトを定期実行する。

## 変更履歴

- 2026-12-23: 初回登録

---
name: "Ryze AI Open SEO MCP Claude Skills"
genre: "mcp-server"
url: "https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 対象URLのリポジトリ名は open-seo-mcp-claude-skills だが、READMEのclone例は ryze-open-seo-mcp-claude-skills を指定する。両者の同一性は不明。 READMEの導入例は Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills を参照しており、対象リポジトリ名と一致しない。導入先の同一性は未確認。ライブ接続にはRyzeのプランまたはトライアルと対象サービスの権限が必要。"
repo: "Ryze-AI-Adgent/open-seo-mcp-claude-skills"
stars: 13152
forks: 432
open_issues: 5
size_kb: 16210
language: "Shell"
created: "2026-08-29"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/stretchcloud/status/2136213577170096581"]
fetched_at: "2026-12-25T08:37:13.849185+00:00"
---

# Ryze AI Open SEO MCP Claude Skills

## 出来ること

- READMEによると、サイト監査、キーワード調査、順位比較、競合分析、被リンク確認、AI参照流入の確認、コンテンツ案作成、広告と自然検索の比較を行うスキルを収録する。Search ConsoleのエクスポートはRyzeなしでも確認できる。接続済みサービスからの取得にはRyze MCPを使用する。

## 目的・背景

- ClaudeからSearch Console、GA4、Google Ads、DataForSEOなどのデータを利用するためのスキルとホスト型MCP接続を提供する。AI参照流入の報告はGA4に依存し、AI回答全体での引用率を直接測定するものとは確認できない。

## 依存関係

- スキルはMIT。ライブツールにはRyzeのプランまたはトライアルが必要。利用する機能に応じてGoogle Search Console、GA4、Google Adsなどの接続権限が必要。利用可能なツールはワークスペースによって異なる。

## 実行条件

- READMEはClaudeのカスタムコネクター設定とClaude Codeのプラグイン導入を案内する。シェル用インストール例にはbashを使用する。対応OSの明示はない。変更には承認が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEではClaudeのSettings → Connectors → Customizeから https://connector.get-ryze.ai/mcp を追加し、サインインして対象ワークスペースとアカウントを接続する。続いてClaude Codeでプラグインを導入し、SEO監査を依頼する。READMEのプラグイン登録コマンドは別名のリポジトリを指定しているため、対象との対応を確認する必要がある。

## 変更履歴

- 2026-12-25: 初回登録

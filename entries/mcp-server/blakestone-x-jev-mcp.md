---
name: "jev-mcp"
genre: "mcp-server"
url: "https://github.com/blakestone-x/jev-mcp"
repo: "blakestone-x/jev-mcp"
license: "MIT"
stars: 25
language: "Python"
created: "2026-09-16"
updated: "2026-12-21"
forks: 3
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2698
archived: false
flags: ["unverified"]
risk_notes: "約130 msという遅延はREADMEの記載。測定条件や対象範囲は提示されたREADME抜粋から確認できず、独立実測ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132468391872958507"]
fetched_at: "2026-12-26T17:10:07.418121+00:00"
---

# jev-mcp

## 出来ること

- MCPサーバーとして、選択肢からの分類（jev_classify）、ルーブリック採点（jev_score）、命題のyes/no判定（jev_check）、候補照合と棄却（jev_match）、指示文らしいテキストのスクリーニング（jev_screen）などを提供する。READMEは、jev_screenをセキュリティ境界や認可判断として扱わないよう説明している。

## 目的・背景

- エージェントから、自由文生成ではなく閉じた回答集合に対する型付き判定を利用するためのMCPサーバー。READMEの設計説明では、信頼度は正しさではなく分布の集中度であり、確率は証明ではないとしている。

## 依存関係

- READMEの手動導入例はuvxからGitHubの固定コミットを指定して起動し、環境変数TYPESAFE_API_KEYを設定する。TypeSafeを経由する構成と記載されている。

## 実行条件

- MCPクライアントからstdioサーバーとして起動する。READMEにはClaude Code、Codex、Cursor向けの設定例がある。キーなしで利用できると説明されているオフラインのHTML・Python例と、キーを要するサーバー利用手順は区別されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の固定コミットを使い、MCPクライアントの実行環境にTYPESAFE_API_KEYを設定して起動する。Claude Codeでは `claude mcp add --scope user jev -e TYPESAFE_API_KEY=... -- uvx --from git+https://github.com/blakestone-x/jev-mcp@153e359ca7602920d1f41cbf67e0ed5a03533191 jev-mcp`、CodexやCursorではREADMEの各設定例に従う。

## 変更履歴

- 2026-12-26: 初回登録

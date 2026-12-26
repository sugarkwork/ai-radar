---
name: "lean-ctx"
genre: "coding-agent"
url: "https://github.com/oplane/lean-ctx"
repo: "oplane/lean-ctx"
license: "Apache-2.0"
stars: 55
language: "unknown"
created: "2026-05-05"
updated: "2026-05-05"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 426283
archived: false
flags: ["unverified"]
risk_notes: "トークン削減率60–95%、キャッシュ再読込で最大99%という数値はREADMEの主張で、独立した実測として確認していない。投稿文は「デフォルトでテレメトリなし」とするが、READMEでは統計共有はセットアップ時の任意 opt-in と記載。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/realfxw/status/2136748872177184955"]
fetched_at: "2026-12-26T10:04:58.262336+00:00"
---

# lean-ctx

## 出来ること

- READMEによると、MCP経由のファイル読み取りをモード指定（full、map、signatures、diffなど）とキャッシュで扱い、シェルフックでgit、npm、cargo、dockerなどのCLI出力を圧縮する。セッションをまたいでタスク・事実・決定を保存するCCP機能と、Streamable HTTP MCPおよび`/v1/tools/call`を提供するHTTPモードも記載されている。READMEはトークン削減率を60–95%、キャッシュ済み読み取りで最大99%と主張しているが、ここでは独立検証済みの数値として扱わない。

## 目的・背景

- AIコーディングエージェントへ渡すファイル内容やシェル出力のノイズを抑え、コンテキスト消費を減らすためのローカルファーストなコンテキスト実行レイヤー。READMEはコードが明示的にクラウド同期を有効化しない限り端末から出ないと説明している。

## 依存関係

- READMEには、インストール方法として公式インストールスクリプト、Homebrew、npm、Cargoが記載されている。ユニバーサルインストールはRust不要と説明されている。各導入経路の詳細な依存条件はここでは確認できない。

## 実行条件

- READMEによると、セットアップ後にシェルとエディター／AIツールを一度再起動してMCPとフックを有効化する。標準MCPクライアントに対応し、`lean-ctx init --agent <tool>`による統合先として26種類のツールを列挙。VS CodeとZedはsetupで自動検出されるMCP設定経由の対応として記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例：`curl -fsSL https://leanctx.com/install.sh | sh`でインストールし、`lean-ctx setup`、シェルとエディター／AIツールを再起動、`lean-ctx doctor`で確認する。効果表示は`lean-ctx gain --live`または`lean-ctx wrapped --week`。生の出力を一時的に見るには`lean-ctx -c --raw "git status"`、現在のシェルで無効化するには`lean-ctx-off`を使う。

## 変更履歴

- 2026-12-26: 初回登録

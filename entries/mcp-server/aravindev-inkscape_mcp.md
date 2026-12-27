---
name: "Inkscape MCP"
genre: "mcp-server"
url: "https://github.com/aravindev/inkscape_mcp"
repo: "aravindev/inkscape_mcp"
license: "MIT"
stars: 130
language: "Python"
created: "2026-05-23"
updated: "2026-12-21"
forks: 24
open_issues: 8
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 64
size_kb: 1926
archived: false
flags: ["unverified"]
risk_notes: "Museとの互換性およびMuseでの設定手順はREADMEで確認できない。READMEの対応環境・テスト記載は作者による説明で、こちらでは実機検証していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2137162328554516952"]
fetched_at: "2026-12-27T20:04:46.287390+00:00"
---

# Inkscape MCP

## 出来ること

- READMEによると、Inkscape MCPはAIエージェントからInkscapeを操作し、パス編集、効果・フィルター適用、LaTeX数式やバーコードの生成、形式変換、文書構造の照会・書き換えなどを行うMCPサーバー。GUI上のライブ操作と、GUIなしのCLI実行を説明している。これらはREADMEに記載された機能であり、独立した実機検証結果ではない。

## 目的・背景

- Inkscapeの操作を会話経由で行い、ライブキャンバス編集やヘッドレスでの一括変換・書き出しを可能にすることを目的としている。

## 依存関係

- READMEではInkscape本体を必要としている。ライブ操作には実行中のInkscapeウィンドウとD-Bus連携を使い、ヘッドレス操作はInkscape CLIを使う。PythonパッケージはPyPIから導入する手順が記載されている。Linuxの例ではpycairo／pygobject用システムヘッダー等の導入も案内されている。

## 実行条件

- READMEはInkscape 1.4.4をUbuntu 24.04、Windows 11、Apple Silicon搭載macOSでテストしたと記載。Python 3.14のバッジがある。Windowsのライブブリッジにはdbus-daemonが別途必要とされ、macOSではdbus、glib、uvの導入例がある。投稿にあるMuseからの利用条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Code向け例では、Inkscapeと必要なシステムヘッダーを導入後、`claude mcp add inkscape_mcp -s user -- uvx inkscape_mcp`を実行し、`claude mcp list`で接続を確認する。初回起動時に拡張機能が自動導入されるため、Inkscapeを再起動する手順も記載されている。

## 変更履歴

- 2026-12-27: 初回登録

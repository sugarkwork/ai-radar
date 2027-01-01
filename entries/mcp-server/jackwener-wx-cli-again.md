---
name: "wx-cli-again"
genre: "mcp-server"
url: "https://github.com/jackwener/wx-cli-again"
repo: "jackwener/wx-cli-again"
license: "Apache-2.0"
language: "Rust"
flags: ["unverified"]
risk_notes: "初期化時はWeChat 4.xを起動・ログインした状態で鍵を取得します。READMEはmacOSで初回の鍵取得時に、復旧モードからSIPのdebug保護を無効化する手順を案内しています。鍵取得の安全性や記載された各機能の実用性は独立検証していません。"
stars: 1399
forks: 2035
open_issues: 8
size_kb: 645
created: "2026-09-14"
updated: "2026-12-31"
archived: false
commits_30d: 37
commits_90d: 37
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/leaf_sanren/status/2138270129632735388"]
fetched_at: "2027-01-01T02:59:18.507147+00:00"
---

# wx-cli-again

## 出来ること

- 公式READMEによると、WeChat 4.xのローカルデータをCLIおよびネイティブMCPから検索・分析できます。MCPはstdioと、本機ループバック上のStreamable HTTPに対応し、読み取り専用ツール34個、Resources 5個、Prompts 4個を内蔵すると記載されています。

## 目的・背景

- ローカルのWeChatデータを扱うためのCLI／MCPツールです。READMEは、データを外部に送らず、ローカルで読み取り専用アクセスする設計と説明しています。

## 依存関係

- READMEでは純Rustの単一バイナリで、Node.jsやPythonの実行環境依存はないと説明されています。

## 実行条件

- READMEに記載された対応OSはmacOS、Linux、Windowsです。初期化と鍵取得にはWeChat 4.xが起動し、ログイン済みであることが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、macOS／Linuxはinstall.sh、Windowsはinstall.ps1で導入し、各OSの案内に従ってwx initを実行、その後wx doctorとwx sessionsで確認します。MCPはwx mcpで起動します。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "flashbrowse"
genre: "agent-framework"
url: "https://github.com/nhrbuilds/flashbrowse"
repo: "nhrbuilds/flashbrowse"
stars: 124
forks: 11
open_issues: 0
size_kb: 3391
language: "Rust"
created: "2026-11-08"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2134228952034206063"]
fetched_at: "2026-12-22T00:22:42.611715+00:00"
---

# flashbrowse

## 出来ること

- ChromeをChrome DevTools Protocol経由で、FirefoxをWebDriver BiDi経由で操作し、ページのアクセシビリティツリーをエージェント向けのテキスト表示に圧縮します。MCP stdioサーバーを備え、Claude Code、Cursor、CodexなどのMCPクライアントから利用できます。READMEは、ステルス機能は基本的なbotチェック向けで、canvas・audio・TLSのフィンガープリントは隠さないこと、Markdown抽出は軽量で完全な記事パーサーの代替ではないことも説明しています。

## 目的・背景

- READMEは、ブラウザー操作とページ内容の圧縮表示を単一のRustバイナリで提供するツールと説明しています。

## 依存関係

- Python、Node、JVMの依存関係はありません。ChromeまたはFirefoxは別途必要なシステム依存です。`flashbrowse setup`で管理対象のChrome for Testingを取得するか、インストール済みブラウザーを指定できます。

## 実行条件

- README記載のプリビルド対象はLinux x86_64/aarch64（glibc 2.39以上）、macOS x86_64/arm64、Windows x86_64です。Linuxバイナリはglibcに動的リンクされます。Chrome利用時はChrome/Chromiumが必要で、Firefox利用時はFirefoxを別途インストールして`--engine firefox`または`FLASHBROWSE_ENGINE=firefox`を指定します。Linuxではブラウザーに必要な共有ライブラリも別途必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のmacOS/Linux向けインストール手順は`curl -fsSL https://raw.githubusercontent.com/nhrbuilds/flashbrowse/main/install.sh | sh`、Windows PowerShell向けは`irm https://raw.githubusercontent.com/nhrbuilds/flashbrowse/main/install.ps1 | iex`です。インストール後、必要に応じて`flashbrowse setup`を実行し、`flashbrowse open https://example.com`でページを開くか、`flashbrowse mcp`でMCPサーバーを起動します。Firefoxは別途インストールが必要です。

## 変更履歴

- 2026-12-22: 初回登録

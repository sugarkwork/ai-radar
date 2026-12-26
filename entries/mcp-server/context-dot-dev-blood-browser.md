---
name: "Blood Browser"
genre: "mcp-server"
url: "https://github.com/context-dot-dev/blood-browser"
repo: "context-dot-dev/blood-browser"
license: "MIT"
stars: 1421
language: "JavaScript"
created: "2026-12-25"
updated: "2026-12-26"
forks: 86
open_issues: 64
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11590
archived: false
flags: ["unverified"]
risk_notes: "933ページ巡回などの性能値はREADME掲載のプロジェクト側ベンチマークで、独立した実測としては確認していない。重いサイトでは差が縮まり、Chromeが速い場合もあるとREADMEに記載されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2136820576287432737"]
fetched_at: "2026-12-26T15:20:43.361791+00:00"
---

# Blood Browser

## 出来ること

- 公式READMEによると、Blood BrowserはページのJavaScript実行後のHTML・テキスト・リンク・JSON取得、クリックや入力を含むブラウザ自動化、スクリーンショット、PDF出力に対応する。MCPサーバーを内蔵し、Claude Code・Codex・Cursorからの利用例がある。CLIにはhtml、markdown、links、extract、eval、screenshot、pdf、serveの例が掲載されている。

## 目的・背景

- READMEでは、スクレイピング、自動化、大規模クロールを用途として挙げ、Chromiumを含まない26 MBのブラウザとして説明している。933ページの巡回などの性能値はREADMEに掲載されたプロジェクト側の比較結果であり、独立実測ではない。READMEは重いサイトでは差が縮まり、Chromeが速い場合もあるとしている。

## 依存関係

- READMEはLinux・macOS向けシェルインストーラーと、Node.jsからnpxで実行する方法を掲載している。Playwright・Puppeteerの接続例ではそれぞれplaywright-core・puppeteer-coreを使い、Selenium例もある。Windows CLIにはAVX2が必要と記載されている。

## 実行条件

- README記載の対応条件は、Linux x64・Arm64（glibc 2.28以降。Ubuntu 20.04、Debian 10、RHEL 8、Amazon Linux 2023を例示）、Apple silicon搭載Mac、Windows x64（CLIはAVX2必須）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux・macOSではREADME記載のシェルインストーラーを実行し、新しいターミナルで `blood-browser html example.com` を実行する。ページのスクリーンショットは `blood-browser screenshot example.com -o page.png`。Node.jsがある場合は `npx -y @context-dot-dev/blood-browser html example.com` の例がある。コマンド実行やインストールは行っていない。

## 変更履歴

- 2026-12-26: 初回登録

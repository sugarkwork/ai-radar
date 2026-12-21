---
name: "Deoptfuscator"
genre: "mcp-server"
url: "https://github.com/Gyoonus/deoptfuscator"
repo: "Gyoonus/deoptfuscator"
license: "MIT"
stars: 484
language: "Python"
created: "2020-04-11"
updated: "2026-12-13"
forks: 60
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 380078
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADME本文は「Name suggestions in jadx-gui」節の途中で終わっているため、投稿にあるClaudeによる名称提案の詳細とMCPツール一覧は、この資料だけでは確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/MalwareBibleJP/status/2134581583378301183"]
fetched_at: "2026-12-21T03:29:51.083929+00:00"
---

# Deoptfuscator

## 出来ること

- 公式READMEによると、AndroidアプリのAPKに含まれる、静的カウンターフィールド由来の不透明述語による制御フロー難読化を除去できます。MCPサーバーを介してエージェントがAPKを処理し、コードを読んで推定した名称を記録する用途も説明されています。APKはインストール・実行せず静的に処理するとしています。

## 目的・背景

- 特定の制御フロー難読化を、分岐の条件が常に同じ結果になると証明できる場合に除去するプロジェクトです。READMEはBlack Hat Arsenal USA 2020での選出とIEEE Access論文を紹介しています。ネイティブライブラリー向けの研究試作はリリースに含まれないと説明されています。

## 依存関係

- README記載の利用方法には、Dockerイメージ、AppleシリコンMac向けHomebrew、またはLinux/macOS向けリリースtarball・Windows x86-64向けリリースzipがあります。jadxプラグインにはjadx 1.5.1以降とDeoptfuscatorコマンドが必要です。

## 実行条件

- READMEでは、Dockerイメージはlinux/amd64、Homebrew利用はAppleシリコン搭載MacのmacOS 15以降、Windows用zipはx86-64とされています。CLIのDocker例では加工後APKを出力し、debug keyで署名すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerで処理する場合、APKを含む作業ディレクトリで `docker run --rm -v "$PWD:/work" ghcr.io/gyoonus/deoptfuscator app.apk` を実行します。READMEの例では `app_deobfuscated.apk` が出力され、zipalignされdebug keyで署名されます。AppleシリコンMacでは `brew install gyoonus/tap/deoptfuscator` の後に `deoptfuscator app.apk --no-sign` を実行する方法も記載されています。

## 変更履歴

- 2026-12-21: 初回登録

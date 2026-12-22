---
name: "Kelvin"
genre: "mcp-server"
url: "https://github.com/hridaya423/kelvin"
flags: ["unverified"]
risk_notes: "ベータ版はKiCadファイルを読み書きし、両エディタで違反判定が異なる場合があるとREADMEが注意しています。プロジェクトのコピーで試し、製造前に差分を確認してください。"
repo: "hridaya423/kelvin"
stars: 782
forks: 70
open_issues: 2
size_kb: 413716
language: "Rust"
created: "2026-12-03"
updated: "2026-12-21"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2135115221526286479"]
fetched_at: "2026-12-21T23:01:56.567024+00:00"
---

# Kelvin

## 出来ること

- 公式READMEによると、KelvinはKiCad 10プロジェクトを開いて保存するオープンソースのPCBエディタです。回路図、基板、Gerber、3Dなどのビューを備え、MCPサーバーとして接続すると、エージェントがプロジェクトを開き、編集操作を行い、チェックやレンダリングを実行できます。これらはREADMEに記載された機能説明で、ここでは独立した実機検証をしていません。

## 目的・背景

- READMEは、回路図から基板、製造データ、組み立てまでを扱うエディタとして紹介しています。エージェントによる変更はReviewモードで確認してから適用できると説明されています。

## 依存関係

- MCPクライアントが必要です。READMEはClaude Code、Codex、Cursor、Droidなどへの接続を案内しています。Linux配布物にはシミュレーション用のngspiceが含まれるとの記載があります。

## 実行条件

- README掲載のKelvin 0.2.1 betaは、macOS 11以降のApple silicon、Windows 10または11のx64、Linux x86_64（glibc 2.35以上）向けです。MCPはstdioで通信し、MCP 2025-06-18を使用するとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式リリースから対象OS向けのKelvin 0.2.1 betaを入手して起動します。READMEではmacOSはApplicationsへ移動、Windowsは展開して`Kelvin.exe`を実行、Linuxは展開して`Kelvin/kelvin`を実行する手順です。2. 同梱CLIの場所を確認し、`kelvin version`でバージョンを確認します。3. Claude CodeをmacOSで接続する例は`/Applications/Kelvin.app/Contents/MacOS/kelvin ax setup --install claude-code`です。他の対応クライアントは引数を置き換えます。4. CLIから使う場合はプロジェクトフォルダで`kelvin mcp`を起動します。アプリで開いている設計へ接続する場合は`kelvin mcp --attach`を使います。

## 変更履歴

- 2026-12-22: 初回登録

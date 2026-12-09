---
name: "Zword"
genre: "mcp-server"
url: "https://github.com/sai2fast/zword"
repo: "sai2fast/zword"
license: "Apache-2.0"
stars: 1737
language: "Rust"
created: "2026-12-07"
updated: "2026-12-09"
forks: 208
open_issues: 25
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 35044
archived: false
flags: ["unverified"]
risk_notes: "速度・品質・正確性に関する数値はREADMEに記載されたプロジェクト側の報告です。独立した再測定や再現性は確認していません。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/TiagerBao/status/2130117100656324929"]
fetched_at: "2026-12-09T17:36:22.577588+00:00"
---

# Zword

## 出来ること

- READMEによると、Zwordは実行ファイル、ライブラリ、ファームウェア、アプリパッケージを解析し、関数の検索・逆コンパイル、参照追跡を行います。MCPサーバーを介してエージェントから利用でき、擬似コードは元の命令を参照できると説明されています。README掲載のベンチマークでは、12,247関数のPython 3.12バイナリを6.71秒で逆コンパイルしたと報告されています。

## 目的・背景

- AIエージェントからバイナリを解析し、関数、呼び出し元、擬似コード、根拠となるバイト列をまとめて参照できるようにするツールとして紹介されています。速度や出力品質の比較はREADMEに記載されたプロジェクト側の測定結果です。

## 依存関係

- READMEは単一のRustバイナリとして配布し、実行時にJVMやPythonは不要と説明しています。ソースからビルドする場合はRust 1.98以降が必要です。WindowsではVisual Studio C++ Build ToolsまたはMinGW-w64が必要と記載されています。

## 実行条件

- READMEに記載された対応OSはLinux、macOS、Windowsです。Quick startでは、配布アーカイブを取得してPATHに追加する方法と、`cargo install --locked --path . --bin zword --bin zword-mcp`でビルドし、`zword-mcp setup`を実行する方法が示されています。setupはClaude Code、Claude Desktop、Cursorへの登録に対応すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、対象OS向けの配布アーカイブを取得して展開し、フォルダーをPATHに追加します。その後、`zword-mcp setup`を実行します。ソースから導入する場合は、Rust 1.98以降を用意し、`cargo install --locked --path . --bin zword --bin zword-mcp`の後に`zword-mcp setup`を実行します。

## 変更履歴

- 2026-12-09: 初回登録

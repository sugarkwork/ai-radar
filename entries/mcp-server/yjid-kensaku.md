---
name: "Kensaku"
genre: "mcp-server"
url: "https://github.com/yjid/kensaku"
repo: "yjid/kensaku"
license: "MIT"
stars: 2180
language: "Rust"
created: "2026-10-24"
updated: "2026-12-21"
forks: 159
open_issues: 22
commits_30d: 50
commit_cadence: "daily"
commits_90d: 100
size_kb: 13425
archived: false
flags: ["unverified"]
risk_notes: "Windows 11での検索速度はREADME記載の作者側ベンチマークで、添付READMEには測定方法・ハードウェア・条件の詳細がない。macOSビルドは未署名・未公証とREADMEに記載。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135040756691964041"]
fetched_at: "2026-12-22T06:04:25.943584+00:00"
---

# Kensaku

## 出来ること

- ローカルのファイル名、PDF・Office文書・EPUB・メール・コードやデータファイルなどの本文、画像内の文字を検索するデスクトップ検索ツール。READMEは意味による検索、入力ミスへの対応、自然言語風の検索例、空白キーでのプレビューを説明している。MCPクライアントからローカル索引を検索する読み取り専用の接続方法も掲載。

## 目的・背景

- ファイル名を覚えていなくても、文書内の語句や内容の意味から手元のファイルを探すことを目的としている。READMEは検索クエリとファイル内容が端末外へ送信されないと説明している。

## 依存関係

- 通常の利用に必要な依存関係は添付READMEに詳しい一覧がない。ソースからビルドする場合はRust stable、Bun 1.1以降、各プラットフォームのWebViewライブラリが必要とREADMEに記載。

## 実行条件

- README記載の対応OSはWindows、macOS、Linux。初回起動時に索引対象フォルダと除外設定を選ぶ。macOS版は未署名・未公証で、初回起動時にシステム設定から許可が必要になる場合がある。

対応言語: ファイル本文検索について中国語・日本語・韓国語に対応するとREADMEが記載。アプリ表示言語としては英語・簡体字中国語・ロシア語を記載しており、両者は別の範囲。（出典: https://github.com/yjid/kensaku）
日本語対応: 日本語のファイル本文検索に対応するとREADMEが明記。これはアプリ表示言語の対応状況を示すものではない。（出典: https://github.com/yjid/kensaku）

## 最短手順

- WindowsではPowerShellで `powershell -ExecutionPolicy ByPass -c "irm https://github.com/yjid/kensaku/releases/latest/download/install.ps1 | iex"` を実行する。macOS・Linuxでは `curl -fsSL https://github.com/yjid/kensaku/releases/latest/download/install.sh | sh` を使う方法がREADMEにある。初回起動後、索引対象フォルダと除外設定を選択する。MCPクライアントでは設定に `{"mcpServers":{"kensaku":{"command":"kensaku-cli","args":["mcp"]}}}` を追加する。

## 変更履歴

- 2026-12-22: 初回登録

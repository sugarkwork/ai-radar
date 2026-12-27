---
name: "Panache"
genre: "mcp-server"
url: "https://github.com/SXP-Simon/Panache"
repo: "SXP-Simon/Panache"
license: "AGPL-3.0"
stars: 1193
language: "Rust"
created: "2026-09-30"
updated: "2026-12-27"
forks: 157
open_issues: 72
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 411050
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と利用手順は作者による記述。独立した実機検証は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2124841833721446862"]
fetched_at: "2026-12-27T12:45:42.288370+00:00"
---

# Panache

## 出来ること

- TXT、DOCX、PDF、RTFの取り込みやテキスト入力から、文章、数式、表、フローチャート、回路図を手書き風ページに配置し、PNG、PDF、画像ZIPとして書き出せるとREADMEに記載。用紙テンプレートまたは撮影した紙の写真に合わせた配置、フォント・インク・レイアウトの調整にも対応すると作者は説明しています。Windows、macOS、LinuxのデスクトップアプリにはローカルMCPサーバーが含まれます。

## 目的・背景

- 文章や数式、図表を手書き風のページにするアプリとしてREADMEで紹介されています。AIクライアントとの連携はデスクトップ版のローカルMCP機能として説明されています。

## 依存関係

- READMEはRustをリポジトリの言語として示しています。デスクトップ版でMCP連携するには、ローカルstdioサーバーに対応したAIクライアントが必要と記載。その他の依存関係はREADME添付内容から確認できません。

## 実行条件

- README記載の配布対象はWindows x64、Apple silicon搭載macOS、Linux x64、Arch Linux x86_64、Android arm64-v8a/x86_64、iOS/iPadOS 15以降。Web版はDockerでセルフホストする案内があります。MCP機能はWindows・macOS・Linuxのデスクトップアプリに含まれ、Web・モバイル版では利用不可とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップアプリを起動し、「App settings → Connect AI client」から設定をコピーして、stdioサーバーに対応するAIクライアントのMCP設定に追加します。クライアント側のMCP設定を再読み込みし、Panacheにインストール済み手書きフォント一覧を返すよう依頼して接続を確認する手順がREADMEにあります。

## 変更履歴

- 2026-12-27: 初回登録

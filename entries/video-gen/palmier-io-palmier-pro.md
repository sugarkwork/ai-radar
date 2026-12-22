---
name: "Palmier Pro"
genre: "video-gen"
url: "https://github.com/palmier-io/palmier-pro"
repo: "palmier-io/palmier-pro"
license: "GPL-3.0"
stars: 14881
language: "Swift"
created: "2026-04-07"
updated: "2026-12-22"
forks: 1174
open_issues: 109
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 21
size_kb: 28817
archived: false
flags: ["unverified"]
risk_notes: "README内のMCP接続URLは取得資料で省略されているため、接続コマンドをそのまま実行できるかは未確認。手順の実用性・再現性は未確認。v0.7.6より後のバイナリはプロプライエタリで、対応するソースコードは公開されていない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122404336865317230"]
fetched_at: "2026-12-22T07:03:22.695225+00:00"
---

# Palmier Pro

## 出来ること

- 公式READMEによると、Palmier ProはmacOS向け動画編集アプリで、タイムライン内で動画・画像を生成でき、Claude、Codex、CursorなどのエージェントをMCP経由で接続できる。アプリ内エージェントも同じプロジェクトで作業できると説明されている。

## 目的・背景

- Swiftで一から開発した動画編集アプリで、AIを編集ワークフローに組み込むことを目指しているとREADMEに記載されている。

## 依存関係

- AI生成にはSeedance、Kling、Nano Banana Proなどのモデルを利用できるとREADMEに記載されている。各モデルの利用条件や料金は、提供された資料では確認できない。

## 実行条件

- Apple Silicon搭載MacとmacOS 26（Tahoe）以降が必要。READMEでは他のプラットフォームは対象外とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アプリを開くとHTTP経由のMCPサーバーを公開する。Claude Codeは `claude mcp add --transport http palmier-pro <URL>`、Codexは `codex mcp add palmier-pro --url <URL>` で登録する手順がREADMEにあるが、提供されたREADMEではURLが省略されている。Cursorはアプリの `Help` → `MCP Instructions` → `Install in Cursor` から設定するか、`~/.cursor/mcp.json` にサーバー設定を追加する。Claude Desktopはアプリの同じメニューからバンドル済み拡張をインストールする。URLが確認できないため接続の再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録

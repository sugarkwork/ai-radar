---
name: "pixelduet"
genre: "mcp-server"
url: "https://github.com/kimjungminn24/pixel-duet"
repo: "kimjungminn24/pixel-duet"
license: "MIT"
stars: 4
language: "Go"
created: "2026-09-13"
updated: "2026-11-06"
forks: 1
open_issues: 1
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 20
size_kb: 1314
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/dextune/status/2119852526350545199"]
fetched_at: "2026-11-25T21:13:05.798884+00:00"
---

# pixelduet

> 出典の確認日時: 2026-11-25 21:12 UTC ～ 2026-11-25 21:13 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 人とモデルがブラウザー上の同じピクセルキャンバスを編集できます。モデル側にはMCPブリッジが `draw_line`、`read_pixels` などのツールを提供し、キャンバスの表示、描画、編集内容の読み取り、会話ができます。人は描画を一時停止してピクセルを編集し、メモを残して再開できます。READMEには `read_pixels` のランレングス圧縮や、図形を少数のパラメーターで描く機能も記載されています。

## 目的・背景

- 人の編集とモデルの描画を同じキャンバスで受け渡し、モデルが人の変更を読み取って続きを描けるようにするツールです。

## 依存関係

- README記載の導入方法は `npx -y pixelduet` または `go install github.com/kimjungminn24/pixel-duet@latest` です。Claude Codeでは `claude mcp add`、Codex CLIでは `codex mcp add` でstdioのMCPブリッジを登録します。

## 実行条件

- READMEはLinux、macOS、Windows向けバイナリーを案内しています。ブラウザーの言語設定に従う韓国語・英語のUI切替が記載されています。モデル連携にはMCPクライアントが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx -y pixelduet` でキャンバスサーバーとブラウザービューアーを起動します。Claude Codeには `claude mcp add -s user pixelduet -- npx -y pixelduet bridge`、Codex CLIには `codex mcp add pixelduet -- npx -y pixelduet bridge` でブリッジを登録します。その後、モデルに「Draw a frog on pixelduet.」のように依頼します。

## 変更履歴

- 2026-12-05: 初回登録

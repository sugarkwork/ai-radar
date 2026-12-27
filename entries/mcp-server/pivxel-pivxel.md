---
name: "Pivxel"
genre: "mcp-server"
url: "https://github.com/Pivxel/Pivxel"
repo: "Pivxel/Pivxel"
license: "MIT"
stars: 34
language: "Rust"
created: "2026-12-03"
updated: "2026-12-26"
forks: 7
open_issues: 0
commits_30d: 54
commit_cadence: "daily"
commits_90d: 54
size_kb: 3822
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131811321394159993"]
fetched_at: "2026-12-27T07:47:36.558648+00:00"
---

# Pivxel

## 出来ること

- ピクセル単位のキャンバスで手描きとMCP経由の編集ができるデスクトップのピクセルアートエディター。MCPのpreviewはグリッドと座標目盛り付きの画像を返し、lintは孤立ピクセル、輪郭の二重コーナー、近似色を検出する。レイヤー、複数フレーム、アニメーションタグ、オニオンスキンに対応し、PNG、スプライトシート、透明・ループGIF、Windowsカーソルを出力できる。タイルマップはタイルセットPNGとTiledの.tmjマップに書き出せるとREADMEに記載。

## 目的・背景

- 手描きでも編集できるグリッド整列済みのピクセルキャンバスを、MCP経由でAIクライアントから操作するためのエディター。READMEは既存のClaudeアプリにMCPで接続し、別のAPIキーは不要と説明している。

## 依存関係

- READMEでは既存のClaudeアプリとのMCP接続を説明している。MP4書き出しにはffmpegが必要。Turbo 2のスプライト生成はNVIDIA GPUとCUDAが必要で、Linuxでは承認後にCUDA 12およびcuDNN 9のランタイムファイルをPyPIから取得できる。

## 実行条件

- READMEはデスクトップエディターとMCP接続方式（Streamable HTTP、HTTP+SSE、stdio、stdio-to-HTTP bridge）を記載しているが、通常利用時に対応するOSや具体的な最低要件はこのREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに掲載された手順: PivxelのGUIを起動し、MCP設定またはクライアント設定コマンドからClaudeアプリを接続する。キャンバスを作成し、手描きまたはMCPツールで編集する。必要に応じてpreviewで確認し、lintで指摘を調べて修正し、PNG・GIF・スプライトシートまたはタイルマップをエクスポートする。READMEは具体的な起動・インストールコマンドをこの範囲で示していない。

## 変更履歴

- 2026-12-27: 初回登録

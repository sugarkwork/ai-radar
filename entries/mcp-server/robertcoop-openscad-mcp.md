---
name: "OpenSCAD MCP Server"
genre: "mcp-server"
url: "https://github.com/RobertCoop/openscad-mcp"
repo: "RobertCoop/openscad-mcp"
stars: 197
forks: 25
open_issues: 7
size_kb: 817
language: "Python"
created: "2025-08-28"
updated: "2026-09-10"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2138878874935271747"]
fetched_at: "2027-01-01T11:31:21.819409+00:00"
---

# OpenSCAD MCP Server

## 出来ること

- OpenSCADモデルのレンダリング、形状の計測、部品間の干渉・クリアランス確認、印刷適性の計測、モデルの書き出しを行うMCPサーバーです。READMEでは、印刷適性についてオーバーハング、厚さ分布、アイランド、サポート推定などの計測項目を案内しています。

## 目的・背景

- AIアシスタントからOpenSCADで3Dプリント向け部品やアセンブリを設計・確認できるようにするプロジェクトです。READMEは、幾何形状の計測や組み立て状態の検査、書き出しを主な用途として説明しています。

## 依存関係

- OpenSCADが必要です。実行にはuv（推奨）またはPython 3.10以降を使用します。サーバーはFastMCPを使って構築されています。

## 実行条件

- READMEではOpenSCAD 2021.01を対応下限とし、利用可能な場合は開発版スナップショットも使うとしています。Claude Code、Claude Desktop、Cursor、Windsurf、VS Codeなどへの設定例が掲載されています。実機での動作はこの確認では検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを用意し、READMEの例に従って `uvx openscad-mcp` で起動します。Claude Codeでは `claude mcp add openscad --transport stdio -- uvx openscad-mcp` を使う設定例があります。OpenSCADがPATHにない場合は、例のように `OPENSCAD_PATH` を指定します。

## 変更履歴

- 2027-01-01: 初回登録

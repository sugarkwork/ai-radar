---
name: "Aseprite MCP"
genre: "mcp-server"
url: "https://github.com/MalloyTheDev/aseprite-mcp"
repo: "MalloyTheDev/aseprite-mcp"
license: "MIT"
stars: 47
language: "Python"
created: "2026-06-12"
updated: "2026-12-11"
forks: 4
open_issues: 33
commits_30d: 58
commit_cadence: "daily"
commits_90d: 100
size_kb: 5940
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・動作説明は作者による記述。独立した実機検証は行っていない。"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/dextune/status/2121249228035125332"]
fetched_at: "2026-12-11T17:20:57.083393+00:00"
---

# Aseprite MCP

## 出来ること

- READMEによると、MCPクライアントからAsepriteのスプライトを作成・編集し、描画、パレット・レイヤー・フレーム・アニメーションタグ管理、PNG/GIF/スプライトシート等への書き出しを行う。全165ツールを掲げ、ランプに沿ったシェーディング、孤立ピクセルや斜線の測定、ループ検証、単一のAsepriteプロセスで複数編集を適用するバッチ機能を説明している。これらはREADME上の機能説明であり、独立検証結果ではない。

## 目的・背景

- READMEでは、AIエージェントが自身の描画を確認しにくい問題に対し、スプライトや編集結果を測定して問題点を返す仕組みを説明している。Aseprite GUIで引き続き編集できる実ファイルを扱うとしている。

## 依存関係

- READMEによると、AsepriteのLuaスクリプトを生成し、Asepriteのバッチモード（`aseprite -b --script ...`）および書き出し用CLIを使う。Python 3.10以上。

## 実行条件

- READMEはClaude Code、Claude Desktop、または任意のMCPクライアントで利用できると記載。Asepriteを必要とし、処理の多くは実際の`.aseprite`ファイルを開いて編集・保存する。ツールにより読み取り、書き出し、Asepriteを起動しない処理もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、Installの手順で導入し、Register with an MCP clientの手順でMCPクライアントに登録する。個別のインストールコマンドは提示されたREADME本文に含まれていない。

## 変更履歴

- 2026-12-11: 初回登録

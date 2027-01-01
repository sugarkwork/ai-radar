---
name: "build123d-mcp"
genre: "mcp-server"
url: "https://github.com/pzfreo/build123d-mcp"
repo: "pzfreo/build123d-mcp"
license: "Apache-2.0"
stars: 226
language: "Python"
created: "2026-04-30"
updated: "2027-01-01"
forks: 34
open_issues: 59
commits_30d: 54
commit_cadence: "daily"
commits_90d: 100
size_kb: 10488
archived: false
flags: ["unverified"]
risk_notes: "README記載のCADGenBench結果は2026年8月の単一実行で、プロンプトも異なる非統制比較。READMEも直接実行の結果は未検証としている。性能比較としての再現性は確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2137690661793260004"]
fetched_at: "2027-01-01T09:06:07.634129+00:00"
---

# build123d-mcp

## 出来ること

- MCP経由でLLMアプリからbuild123d CADモデルを作成し、プレビュー描画、形状計測、誤りの修正、STEP・STL・SVG・DXF形式での出力を行う。小さな手順ごとにモデルを作り、途中で結果を確認する使い方を説明している。READMEは単体のチャットボットやCADソフトではなく、LLMアプリが利用するCADツールボックスと位置付けている。

## 目的・背景

- CADスクリプト全体を一度に書く代わりに、形状を段階的に構築して描画や計測で確認するためのMCPサーバー。READMEは既存CADファイルの編集と有効な出力の作成を得意と説明するが、掲載ベンチマークは単一実行かつ異なるプロンプトの比較であり、一般的な性能を確定するものではない。

## 依存関係

- 通常利用ではuvとMCP対応のLLMアプリが必要。README例では `uv tool run --python 3.12 build123d-mcp@latest` を使う。サーバーは通常stdioで動作し、LLMアプリがローカルの子プロセスとして起動する。

## 実行条件

- READMEはPython 3.11、3.12、3.13、3.14をサポートすると記載。Claude、Cursor、VS Code、Continue、Cline、Codex CLIなどのMCP対応アプリから利用する設定例がある。最初の起動時にCADライブラリをダウンロードし、一部のCAD操作は遅いため、Codex向けには起動タイムアウト120秒、ツールタイムアウト300秒を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvで `uv tool run --python 3.12 build123d-mcp@latest --version` を実行して起動確認し、同じcommandとargsをLLMアプリのMCP設定に追加する。接続後は一度に一つの形状要素を作り、重要な段階で描画または計測し、検証してからエクスポートする。

## 変更履歴

- 2027-01-01: 初回登録

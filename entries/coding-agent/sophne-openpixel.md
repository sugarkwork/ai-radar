---
name: "OpenPixel"
genre: "coding-agent"
url: "https://github.com/sophne/openpixel"
repo: "sophne/openpixel"
license: "MIT"
stars: 27
language: "HTML"
created: "2026-11-19"
updated: "2026-12-25"
forks: 3
open_issues: 3
commits_30d: 24
commit_cadence: "daily"
commits_90d: 53
size_kb: 30537
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131637677858722265"]
fetched_at: "2026-12-27T11:39:30.740510+00:00"
---

# OpenPixel

## 出来ること

- ピクセルアートの2Dキャンバスと3Dボクセル表示を備え、描画ツール、レイヤー、フレーム、オニオンスキンなどを利用できます。スプライトを3D化し、PNG、SVG、HTML、GIF、スプライトシート、MagicaVoxel `.vox`、OBJ形式へ書き出せます。MCPサーバーを内蔵し、対応するMCPクライアントから描画・レビュー・修正を行えます。READMEによると、エージェント編集はアプリ上に反映され、取り消し可能で、編集ごとのスコアと問題点も返されます。

## 目的・背景

- ピクセルアートのスプライトと、ピクセルアート風に描画する3Dボクセルモデルを同じエディターで扱い、MCPエージェントとの共同編集を可能にするアプリです。

## 依存関係

- ソースからビルドする場合、Node.js 22、Rust、`wasm32-unknown-unknown` ターゲット、wasm-bindgen-cli 0.2.100 が必要です。アプリはElectron、React、Rustを使用します。

## 実行条件

- macOS 12以降（Apple siliconまたはIntel）、Windows 10以降（64-bit）、またはglibcを備えた64-bit（x64）Linuxに対応する配布版がREADMEに記載されています。MCP接続ではアプリに同梱された `openpixel` を `--mcp` 付きで起動します。READMEにはClaude向けのOS別設定例と、他のエージェントではMCP設定に同じコマンドを使う旨があります。HTTP接続の `--mcp-http 8765` はローカルのみで提供され、その接続のエージェントが開閉できるファイルはDocuments内のOpenPixelフォルダーに限られると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アプリを起動し、Agentsページに表示される自分の環境向けコマンドを使ってMCPクライアントを接続します。Claude向けの例では、macOSは `/Applications/OpenPixel.app/Contents/Resources/core/openpixel --mcp`、Linuxは `~/.local/share/OpenPixel/bin/openpixel --mcp`、Windowsは `%LOCALAPPDATA%\Programs\OpenPixel\resources\core\openpixel.exe --mcp` を指定します。正確な設定コマンドはAgentsページの案内を参照してください。

## 変更履歴

- 2026-12-27: 初回登録

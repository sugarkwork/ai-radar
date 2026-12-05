---
name: "Procedura"
genre: "3d-motion"
url: "https://github.com/SpatiaOS/Procedura"
repo: "SpatiaOS/Procedura"
stars: 487
forks: 32
open_issues: 2
size_kb: 1565
language: "TypeScript"
created: "2026-08-27"
updated: "2026-10-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 8
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119693976265474176"]
fetched_at: "2026-11-23T19:16:24.773362+00:00"
---

# Procedura

> 出典の確認日時: 2026-11-23 19:15 UTC ～ 2026-11-23 19:16 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- テキストまたは参照画像をもとに、編集可能な3Dモデルを作成する。READMEによると、パーツごとに形状を作り、形状の確認・改善とマテリアル設定を行い、可動部用ファイルも出力する。出力例はOpenSCADソース、OBJメッシュ、マテリアル付きモデル、プレビュー画像、USD・URDFファイル。

## 目的・背景

- CodexまたはClaude CodeのMCP経由で、現在のエージェントセッションのモデルを使って3Dモデルを作るツールとして案内されている。別途モデルAPIキーは不要とREADMEに記載。

## 依存関係

- クイックスタートにはGit、curl、Python 3.11以降（venv対応）、CodexまたはClaude Codeが必要。Linux x86_64向けセットアップスクリプトはBun、OpenSCAD、Blender、Pythonパッケージをインストールする。物理チェックには別途Isaac Simが必要。

## 実行条件

- エージェントへのサインインが必要。セットアップ後にエージェントを起動し、モデルを依頼する。大きなモデルの処理には数時間かかる場合があるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux x86_64ではREADME記載のインストールコマンド `curl -fsSL https://raw.githubusercontent.com/SpatiaOS/Procedura/main/scripts/install-mcp.sh | bash -s -- --agent both` を実行し、プロジェクトフォルダでCodexまたはClaude Codeを起動する。入力画像を使う場合はPNGの絶対パスを指定して依頼する。既存クローンからのセットアップや他プラットフォームの手順はMCPガイドを参照。

## 変更履歴

- 2026-12-05: 初回登録

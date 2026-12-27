---
name: "DrawAI"
genre: "agent-framework"
url: "https://github.com/Renaissance-Mind/DrawAI"
repo: "Renaissance-Mind/DrawAI"
license: "Apache-2.0"
stars: 214
language: "Python"
created: "2026-06-15"
updated: "2026-12-02"
forks: 21
open_issues: 4
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 37
size_kb: 94794
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2125110918405108057"]
fetched_at: "2026-12-27T23:20:56.874412+00:00"
---

# DrawAI

## 出来ること

- ビットマップの論文図、技術図、スライド画像を、編集可能なSVGやPPTXとして再構成するツール。Agent Session、ブラウザー上のWorkbench、CLIから利用できる。Workbenchでは画像生成、複数画像の変換、処理段階の進捗確認に対応し、ページ内の文字・図形・線・表・グラフ・画像を編集できるPPTXを出力する。

## 目的・背景

- READMEでは、ラスター画像を編集可能な構造・文字・部分素材に再構成し、確認や後続編集ができる状態で出力することを目的としている。

## 依存関係

- 基本インストールにはネイティブPPTツール、Sessionの計画機能、テンプレート、Images APIが含まれる。Workbench、LLM/Agent SDK、ローカル視覚モデル、システムプレビュー機能は必要に応じて追加する。モデル重みとGPU環境は選択した処理器が必要とする場合に準備する。

## 実行条件

- README記載の基本インストールは `uv tool install --python 3.12 .`。ソースからインストールする場合はNode.js 20.19以上または22.12以上が必要で、インストール時にフロントエンドをビルドする。既存wheelからのインストールでは、実行時にNode.jsやソースディレクトリは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースのコードディレクトリで `uv tool install --python 3.12 .`、`drawai setup`、`drawai doctor` を実行する。CodexでSession利用する場合は `drawai setup --agent codex`、Workbench利用では `drawai setup --enable workbench` の後に `drawai workbench` を実行する。

## 変更履歴

- 2026-12-27: 初回登録

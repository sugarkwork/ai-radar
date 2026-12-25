---
name: "claude-devtools"
genre: "coding-agent"
url: "https://github.com/matt1398/claude-devtools"
repo: "matt1398/claude-devtools"
stars: 4102
forks: 318
open_issues: 54
size_kb: 108150
language: "TypeScript"
created: "2026-02-07"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 13
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2133614613564694634"]
fetched_at: "2026-12-25T01:55:21.253911+00:00"
---

# claude-devtools

## 出来ること

- README によると、ファイルパスと内容、検索結果、編集差分、ツール入出力、サブエージェントの実行ツリーを表示できる。ターンごとのトークン内訳、プロジェクトメモリの閲覧、Markdown・JSON・プレーンテキストへのエクスポート、SSH 経由のリモートセッション閲覧にも対応する。API キーやラッパーは不要とされる。

## 目的・背景

- Claude Code の端末表示では省略されるツール呼び出しの詳細を、ローカルに保存されたログから確認するためのツール。README はコンテキスト内のトークンを7カテゴリに分類して表示すると説明している。

## 依存関係

- Claude Code の保存済みログとセッショントランスクリプトを使用する。SSH 閲覧では ~/.ssh/config を読み、エージェント転送と鍵認証をサポートすると README に記載されている。開発用パッケージの依存関係は添付範囲では不明。

## 実行条件

- README は macOS（Apple Silicon・Intel）、Linux、Windows、Docker を案内している。ローカルログの保存先は ~/.claude/。OS の最低バージョンは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS では `brew install --cask claude-devtools`。直接導入する場合は [Releases](https://github.com/matt1398/claude-devtools/releases/latest) から OS に合うパッケージを選ぶ。macOS はアーキテクチャに合う dmg を Applications に移し、初回は右クリックから開く。Linux は AppImage・deb・rpm・pacman、Windows は exe が案内されている。Docker は `docker compose up` を使用する。

## 変更履歴

- 2026-12-25: 初回登録

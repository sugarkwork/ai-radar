---
name: "Game Dev Studio"
genre: "coding-agent"
url: "https://github.com/toilanguyen2910/game-dev-studio"
repo: "toilanguyen2910/game-dev-studio"
license: "MIT"
stars: 3
language: "Shell"
created: "2026-06-24"
updated: "2026-09-21"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 208
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2138719341654716626"]
fetched_at: "2027-01-01T06:42:45.415519+00:00"
---

# Game Dev Studio

## 出来ること

- ゲーム制作向けのエージェント定義10種、再利用可能なスキル10種、制作テンプレート7種、7段階の制作ワークフローを提供する。READMEではOpenClaw、Claude Code、Codex CLI、Gemini CLI、Cursor向けの設定方法を案内。Godotの小規模な2Dサンプルが付属し、Unity向けはワークフローガイド、Unreal向けはバージョン参照と公式ドキュメントへのリンクを含む。

## 目的・背景

- ゲームの企画・設計・アーキテクチャ・試作・制作・QA・リリースを、成果物をレビューしながら進めるための再利用可能な出発点をまとめたリポジトリ。エージェント間の協業手順は「質問→選択肢→決定→ドラフト→承認」と説明されている。

## 依存関係

- README記載の導入にはGitと、対応するAIコーディングエージェント環境のいずれかが必要。実行するサンプルに応じてゲームエンジンが必要で、READMEの前提条件にはGodot 4.7.2、Unity 6.3 LTS、Unreal Engine 5.8が挙げられている。

## 実行条件

- GodotサンプルはGodot 4.7.2で `examples/godot/project/project.godot` を開いて実行する手順がREADMEにある。ヘッドレス確認例は `godot --headless --path examples/godot/project --quit-after 2`。インストーラーの案内はBashとPowerShellの両方が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneしてディレクトリへ移動し、`bash scripts/install.sh --help` または `pwsh -File scripts/install.ps1 -Help` で導入 विकल्पを確認する流れ。GodotサンプルはGodot 4.7.2でプロジェクトを開いてPlayを押す。導入やサンプルの独立した動作確認は行っていない。

## 変更履歴

- 2027-01-01: 初回登録

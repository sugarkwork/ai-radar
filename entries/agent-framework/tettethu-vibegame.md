---
name: "VibeGame"
genre: "agent-framework"
url: "https://github.com/tettethu/VibeGame"
repo: "tettethu/VibeGame"
license: "Apache-2.0"
stars: 422
language: "Python"
created: "2026-08-12"
updated: "2026-11-21"
forks: 44
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 12865
archived: false
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/dextune/status/2125907429586006389"]
fetched_at: "2026-12-31T01:29:16.707187+00:00"
---

# VibeGame

## 出来ること

- Claude CodeまたはOpenAI Codexをエージェント実行環境として、ゲーム開発の目標を与えて開発を進められる。READMEではPhaserを標準のゲーム開発ワークフローとアートパイプラインの対象としている。実験的なGodot 4用CLI、ゲーム実行・確認用コマンド、エージェントとのやりとりやゲームプロパティの編集に使うWebダッシュボードも記載されている。Objectsエディターはファイル変更の競合を検出し、ローカル編集を復旧用に保持するとREADMEにある。

## 目的・背景

- プロンプトからゲームを開発するためのAIエージェントチームとゲームエンジンを備えたフレームワークとして公開されている。READMEには技術レポートとデモへの案内がある。

## 依存関係

- README記載の前提条件はPython 3.12以降、uv、tmux、およびClaude CodeかCodexのいずれか。標準セットアップではNode.jsとnpmは不要とされている。

## 実行条件

- READMEの標準手順はリポジトリをcloneしてsetup.shを実行し、プロジェクト内でvibegame init、vibegame startを実行する。OS要件はREADMEに明記されていない。Godotは実験的対応で、マルチエージェントのビルドワークフローとアートパイプラインはPhaserのみと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
```sh
git clone https://github.com/tettethu/VibeGame
cd VibeGame
./setup.sh
mkdir my-game && cd my-game
vibegame init
vibegame start
```
Claude CodeまたはCodexにセットアップさせる場合は、READMEの案内に従い`@docs/SETUP.md`を読むよう指示する。Codexではセットアップ後に`vibegame setup codex-hooks`を実行し、Codex側でhooksを信頼する追加手順がREADMEに記載されている。

## 変更履歴

- 2026-12-31: 初回登録

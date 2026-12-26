---
name: "Glitchless"
genre: "mcp-server"
url: "https://github.com/glitchless-gg/glitchless"
repo: "glitchless-gg/glitchless"
stars: 66
forks: 5
open_issues: 0
size_kb: 42397
language: "JavaScript"
created: "2026-10-21"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2132596501792931861"]
fetched_at: "2026-12-26T12:53:35.914417+00:00"
---

# Glitchless

## 出来ること

- ゲームにSDKを組み込み、フレーム時間、スタッター、エラー、レベル進行、死亡地点、プレイヤー離脱などを収集・表示する。MCPサーバーから本番データを参照でき、実行中のゲームにはWebMCPツールを公開できる。対応対象としてUnity 6.0 LTS以降、Godot 4.5以降、Unreal Engine 5.8・5.9、Three.js、GameMaker 2024.2以降、Roblox、Phaser、Babylon.js、PlayCanvasをREADMEが挙げている。

## 目的・背景

- ゲーム開発エージェントがプレイヤーの実際の遊び方を把握できるよう、プレイヤー行動や不具合の観測データを提供するプロジェクト。README掲載のStarlift事例では、チュートリアルをスキップしたプレイヤーの離脱を確認し、スキップ時にゲームを開始する変更後、スキップした37人中36人がプレイに進んだとプロジェクト側が報告している。

## 依存関係

- サーバーはNode.js 20以降。READMEではサーバーにnpm依存関係がないとしている。各ゲーム向けSDK・アダプターの個別依存関係はREADME本文の記載範囲では不明。

## 実行条件

- Node.jsが動作する環境で、ファイルストアを使った単一サーバーとして実行可能。ノートPC、VPS、コンテナでの実行をREADMEが案内している。Glitchless Cloudは月5,000プレイセッションまで無料とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはサーバー起動例として `npm run server` を示している。ゲームへの導入は対象エンジン別のSDK手順に従い、導入後に収集データをダッシュボードまたはMCPサーバーから確認する。

## 変更履歴

- 2026-12-26: 初回登録

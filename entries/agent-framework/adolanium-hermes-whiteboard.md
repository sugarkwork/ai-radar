---
name: "Hermes Whiteboard"
genre: "agent-framework"
url: "https://github.com/Adolanium/hermes-whiteboard"
repo: "Adolanium/hermes-whiteboard"
license: "MIT"
stars: 123
language: "JavaScript"
created: "2026-11-10"
updated: "2026-12-16"
forks: 8
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 29
size_kb: 2743
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順は独立した実機検証をしていません。導入後の実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/GitTrend0x/status/2121815476053402023"]
fetched_at: "2026-12-17T10:15:36.880741+00:00"
---

# Hermes Whiteboard

## 出来ること

- Hermes Desktop向けのエージェント型ホワイトボード。READMEによると、文章で計画を伝えるとルート・列・マップ形式で配置し、ルートを実行すると各地点の作業を最大3エージェントで進め、前段の成果を次へ渡して最後に概要を作成します。ノートのグループ化、選択項目への質問、結果のノート化、HermesチャットやKanbanとの連携、Markdown・CSV出力も記載されています。これらはREADMEの説明であり、独立検証済みの性能・効果ではありません。

## 目的・背景

- 計画や粗いメモをホワイトボード上で整理し、Hermesのエージェントに作業を依頼するためのDesktopプラグインです。

## 依存関係

- Hermes Desktopのプラグインとして導入します。AI処理には選択中のHermesプロファイルのモデルと、そのモデル提供元の通常の利用料金が適用されるとREADMEに記載されています。

## 実行条件

- README記載の導入手順は `hermes plugins install Adolanium/hermes-whiteboard`。コマンドラインから導入したDesktopプラグインは初期状態でオフのため、Hermes Market › Plugins（旧画面では Capabilities › Plugins）でWhiteboardを有効にし、サイドバーから開きます。複数プロファイルでチャットツールを使う場合は各プロファイルにも個別導入・有効化が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hermes Desktopのコマンドラインで `hermes plugins install Adolanium/hermes-whiteboard` を実行します。
2. Hermes Market › Plugins（旧画面では Capabilities › Plugins）でWhiteboardを有効にします。
3. サイドバーからWhiteboardを開き、計画を入力します。ルート実行やノートへの操作は画面上で明示的に開始します。

## 変更履歴

- 2026-12-17: 初回登録

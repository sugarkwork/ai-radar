---
name: "Co-op Anything"
genre: "coding-agent"
url: "https://github.com/cranebeaker/coop-anything"
repo: "cranebeaker/coop-anything"
flags: ["unverified"]
risk_notes: "機能やゲーム内テストの説明はリポジトリ作者による記述で、独立した実機検証は未確認です。具体的な実行条件や全対応ゲームの範囲もREADMEだけでは確定できません。"
stars: 2376
forks: 330
open_issues: 236
size_kb: 7749
language: "Python"
created: "2026-10-16"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/BeyondTheBoxCN/status/2137352835977417108"]
fetched_at: "2026-12-28T04:47:41.234483+00:00"
---

# Co-op Anything

## 出来ること

- READMEでは、AIコーディングエージェントに既存の協力プレイMODの調査・修正をさせたり、未対応ゲーム向けにMODを作らせたりするための手順とスキルを案内しています。協力プレイの同期テスト用ツール群や、ゲームへの導入・Steam経由の接続に関するガイドも掲載されています。これらの機能説明と実績例は作者の記述です。

## 目的・背景

- シングルプレイゲームを友人と遊ぶための協力プレイMODを、エージェントと開発・テストすることを目的とするリポジトリです。READMEは、既存MODを仕上げる経路と、ゼロから作る経路を分けて説明しています。

## 依存関係

- READMEはClaude Code、Codex、Gemini CLI、Cursor、OpenCodeなどのエージェントを例示しています。ゲームやMOD方式に応じてSDKコンパイラ、リバースエンジニアリングツール、ゲーム用MODローダー等を使う例もあります。個別ゲームで必要な依存関係は対象ゲームと作業経路によります。

## 実行条件

- READMEのクイックスタートは、対応するコーディングエージェントにリポジトリを読ませ、対象ゲームを指定する手順です。MCPサーバーの例ではPythonを使います。OS、Pythonの対応バージョン、各ゲームの具体的な実行条件は、提示されたREADME本文からは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、エージェントへ「Read https://github.com/cranebeaker/coop-anything and follow AGENTS.md. I want to play <game> in co-op with my friends.」と指示します。MCPを使う場合は、リポジトリを取得した後、README記載の `claude mcp add coop-anything -- python <clone>/tools/mcp/coop_mcp.py` を設定例として参照します。

## 変更履歴

- 2026-12-28: 初回登録

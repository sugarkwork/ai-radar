---
name: "Ekko Studio"
genre: "agent-framework"
url: "https://github.com/EKKOLearnAI/ekko-studio"
repo: "EKKOLearnAI/ekko-studio"
license: "unknown"
flags: ["unverified"]
risk_notes: "添付READMEではライセンスの種類を確認できません。 GitHub APIでライセンスを確認できていません。"
stars: 12066
forks: 1492
open_issues: 644
size_kb: 239318
language: "TypeScript"
created: "2026-04-11"
updated: "2026-12-22"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2135586249020694801"]
fetched_at: "2026-12-23T05:32:12.692487+00:00"
---

# Ekko Studio

## 出来ること

- 公式READMEによると、Ekko Agent、Hermes Agent、Claude Code、Codexなどを接続し、チャット、グループチャット、ビジュアルワークフローで利用できます。共有チャット、ファイル、音声、メディア、ログ、利用状況などのワークスペース機能も記載されています。投稿者は「ローカル優先の多Agentデスクトップ作業台」と説明していますが、その評価表現は独立に確認していません。

## 目的・背景

- READMEは、エージェントごとの作業をStudioのワークスペースにまとめ、デスクトップまたはWebから同じ作業を追えるものとして説明しています。BOTに専用ワークスペースを割り当てたり、エージェントをグループチャットに参加させたり、手順をビジュアルワークフローでつないだりできます。

## 依存関係

- コーディングエージェントはStudioバックエンドを実行するマシン上で動き、そのCLIを同じマシンにインストールする必要があるとREADMEにあります。エージェントごとの追加依存関係は添付READMEの確認範囲では特定できません。

## 実行条件

- READMEはWindows、macOS、Linuxでの実行、npmまたはDockerによるセルフホスト、iOS・Android用コンパニオンアプリからの接続を案内しています。Hermesはデスクトップ版とDocker版にランタイムが同梱され、npm版は既存のHermesインストールを検出するとしています。利用できるモデル、ツール、コンテキスト制御はランタイムによって異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startへの案内に従い、デスクトップ版をダウンロードするか、npmまたはDockerでStudioを用意します。コーディングエージェントを使う場合は、Studioバックエンドの実行マシンに対象CLIをインストールし、Studioでエージェント、ワークスペース、権限モードを選んで会話を開始します。具体的なインストールコマンドは添付READMEの確認範囲に含まれていません。

## 変更履歴

- 2026-12-23: 初回登録

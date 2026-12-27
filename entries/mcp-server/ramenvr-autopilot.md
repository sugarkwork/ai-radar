---
name: "Aura Autopilot"
genre: "mcp-server"
url: "https://github.com/ramenvr/autopilot"
repo: "ramenvr/autopilot"
license: "Apache-2.0"
stars: 974
language: "Python"
created: "2026-10-30"
updated: "2026-12-22"
forks: 91
open_issues: 12
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 100
size_kb: 7744
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Dadiefz/status/2131454058032718057"]
fetched_at: "2026-12-27T16:35:16.070226+00:00"
---

# Aura Autopilot

## 出来ること

- ゲームのレベル探索、テスト、動作検証、目標達成を、プロンプトに基づいて実行しレポートを生成する仕組みです。READMEでは、実行時にゲームのソースを読み、PIEウィンドウを起動してプレイすると説明しています。Claude CodeまたはCodexからMCPサーバー経由でも利用できます。これらの機能説明は公式READMEの記述で、独立した動作検証ではありません。

## 目的・背景

- READMEは、ゲームを継続的にプレイして学習し、プレイテストを行うシステムとして説明しています。ゲームエンジン上での探索やテストを、開発者やコーディングエージェントから実行する用途です。

## 依存関係

- READMEによると、オンボーディングでagent serviceとLLM・decision modelを設定します。Auraアカウントでの利用またはBYOKが選べ、BYOKではTypeSafe API keyが必要とされています。

## 実行条件

- READMEには、Unreal Engine 5、Unity 6、Godot 4、Roblox Studioへの対応と、WindowsおよびmacOS向けビルドが記載されています。エンジン別に対応版が異なり、READMEではUnreal Engine 5.4〜5.8、Unity 6 v6000.0以降、Godot 4.7以降としています。Roblox StudioではWindowsまたはmacOS上でインストールスクリプトを実行し、MCPサーバーを有効化する手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの案内に従って、利用するエンジンとOS向けのAutopilotビルドを取得し、プロジェクトへ追加します。
2. エンジン内のAutopilot画面からオンボーディングを完了します。
3. Claude CodeまたはCodexで使う場合は、`autopilot connect claude`または`autopilot connect codex`を一度実行します。
4. エージェントに「Use Autopilot to ...」と指示します。

## 変更履歴

- 2026-12-27: 初回登録

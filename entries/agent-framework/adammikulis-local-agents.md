---
name: "Local Agents"
genre: "agent-framework"
url: "https://github.com/adammikulis/local-agents"
repo: "adammikulis/local-agents"
stars: 78
forks: 8
open_issues: 2
size_kb: 113038
language: "GDScript"
created: "2024-03-14"
updated: "2026-10-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135669248491942241"]
fetched_at: "2026-12-23T19:53:59.597625+00:00"
---

# Local Agents

## 出来ること

- READMEによると、Godot内でローカルLLMを動かし、NPC向けの会話文とアクション要求を扱えます。`LocalAgentsAgent`ノードがモデル出力を返し、`action_requested(action, params)`シグナルでゲーム側へアクションを渡します。ゲーム側で要求を解釈して状態やアニメーションに反映する設計です。READMEには音声合成・音声認識、メモリーグラフ、複数エージェントのデモも記載されています。

## 目的・背景

- READMEでは、会話文をモデルで生成し、キャラクターの次の行動もモデルに決めさせつつ、その行動をゲーム側で処理する用途として説明されています。惑星シミュレーションなどの同梱例も案内されています。

## 依存関係

- README記載では、Godotプラグインに加えて、C++ GDExtensionのネイティブバイナリとGGUF形式のモデルが必要です。ネイティブ拡張はllama.cpp、whisper.cpp、Piperを利用すると説明されています。新規cloneには拡張とモデルが含まれず、両方を用意する必要があります。

## 実行条件

- README記載では、対応プラットフォーム向けの拡張バイナリを取得するか自分でビルドし、GGUFモデルを用意してGodotでプラグインを有効にします。モデル推論はプレイヤーのマシン上で動作し、クラウドサービス、APIキー、インターネット接続は不要と説明されています。ビルド手順はmacOS/Linux/Windows向けを案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) 対応プラットフォームの`localagents-<platform>-bin`成果物を取得し、`addons/local_agents/gdextensions/localagents/bin/`へ展開する（または`addons/local_agents/gdextensions/localagents`で依存取得・ビルドを行う）。2) Godotでプラグインを有効化し、Local AgentsパネルのDownloadsタブからモデルを取得する。3) `addons/local_agents/examples/AgentQuickstart.tscn`を開いて実行し、プロンプトを入力する。コードから使う場合は`LocalAgentsAgent`を配置し、`configure()`、`model_output_received`への接続、`think(prompt)`の呼び出しを行うとREADMEに記載されています。

## 変更履歴

- 2026-12-23: 初回登録

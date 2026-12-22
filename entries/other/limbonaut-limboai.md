---
name: "LimboAI"
genre: "other"
url: "https://github.com/limbonaut/limboai"
repo: "limbonaut/limboai"
license: "MIT"
stars: 3211
forks: 173
open_issues: 57
size_kb: 10681
language: "C++"
created: "2023-07-26"
updated: "2026-12-21"
archived: false
commits_30d: 24
commits_90d: 27
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134212141259387277"]
fetched_at: "2026-12-22T09:50:26.220984+00:00"
---

# LimboAI

## 出来ること

- Godot 4向けにBehavior Treeと階層型State Machineを提供する。BehaviorTreeリソースをエディタで作成・編集し、BTPlayerノードで実行できる。コンポジット、デコレーター、条件タスクを組み合わせて実行順や分岐を設定でき、GDScriptで独自タスクや状態を作成できる。Blackboardでタスク間のデータを共有し、BTSubtreeで別リソースのツリーを呼び出せる。HSMはコードで状態と遷移を設定し、BTStateを使ってBehavior Treeと組み合わせられる。READMEにはビジュアルデバッガー、デモとチュートリアルも記載されている。

## 目的・背景

- ゲーム内のキャラクターや敵などのエージェントに、モジュール化された複雑な振る舞いを作成するためのプラグイン。投稿文にある巡回、音の調査、低体力時の撤退などの個別の敵挙動は、投稿者が示した利用例であり、READMEで実装・実行を個別に確認したものではない。

## 依存関係

- Godot Engine向け。GDExtension版またはC++モジュール版として利用できる。GDExtension版はカスタムエンジンビルド不要とREADMEに記載されている。

## 実行条件

- README記載の現行対応はGodot 4.8。プラグインの版によって対応Godot版が異なり、READMEでは1.8.xはGodot 4.6/4.7、1.7.xは4.6/4.7、1.6.xは4.4/4.5/4.6などの対応表が示されている。HSMのセットアップと初期化にはコードが必要で、GUIエディタはない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのFirst stepsにあるGetting startedガイドに従って導入する。READMEによれば、デモはリポジトリのdemoフォルダまたはReleasesから入手でき、開始例としてdemo/scenes/showcase.tscnを実行する。Behavior TreeはBehaviorTreeリソースとして作成し、BTPlayerノードで実行する。

## 変更履歴

- 2026-12-22: 初回登録

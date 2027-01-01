---
name: "Fluid Behavior Tree"
genre: "agent-framework"
url: "https://github.com/ashblue/fluid-behavior-tree"
repo: "ashblue/fluid-behavior-tree"
license: "MIT"
stars: 1191
language: "C#"
created: "2018-04-16"
updated: "2026-05-08"
forks: 127
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1899
archived: false
flags: ["unverified"]
risk_notes: "元投稿が述べる0.39 µs/tickおよび勝率42%は添付READMEでは確認できず、計測条件も不明です。READMEは実行時ビジュアライザーやテストについて説明していますが、対象バージョンの実機動作や性能は独立確認していません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138575908550422727"]
fetched_at: "2027-01-01T09:30:18.447810+00:00"
---

# Fluid Behavior Tree

## 出来ること

- Unity向けのコード主導型ビヘイビアツリー。Sequence、Selector、Action、Condition、Decoratorなどのノードをビルダーで組み、毎フレームTickして実行できます。独自の再利用ノードを追加でき、ゲーム実行中のUnity Editorでツリーを可視化できます。READMEには標準ノード群とユニットテストについても記載されています。

## 目的・背景

- READMEは、大規模プロジェクトでの保守性を高めるためコード主導・Builderパターンを採用したと説明しています。元投稿はベンチマーク性能と勝率を主張していますが、READMEには比較測定の記載がありません。

## 依存関係

- README記載の導入方法では、Unity Package ManagerからNPM scoped registryを使い、`com.fluid.behavior-tree` パッケージを参照します。提示例のバージョンは2.2.0です。

## 実行条件

- Unityプロジェクトで利用します。READMEの例では`MonoBehaviour`から`Awake`でツリーを構築し、`Update`で`Tick()`を呼びます。ビジュアライザーはゲーム実行中に利用でき、ツリー格納変数を`public`または`[SerializeField]`にする必要があると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `Packages/manifest.json`にNPM scoped registry（URL `https://registry.npmjs.org`、scope `com.fluid`）と依存パッケージ`com.fluid.behavior-tree`（README例では`2.2.0`）を追加します。C#で`BehaviorTreeBuilder(gameObject)`から`.Sequence()`などのノードを組み、`.End().Build()`で構築して保持します。`Update()`から`_tree.Tick()`を呼びます。カスタムアクションは`ActionBase`を継承して`OnUpdate()`を実装し、ビルダー拡張から`AddNode`で追加できます。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "NPBehave"
genre: "agent-framework"
url: "https://github.com/meniku/NPBehave"
repo: "meniku/NPBehave"
license: "MIT"
stars: 1278
language: "C#"
created: "2016-07-02"
updated: "2025-03-16"
forks: 209
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 793
archived: false
flags: ["unverified"]
risk_notes: "投稿にある1.06 µs/tick、勝率39%、連続攻撃率11%などの比較値はREADMEでは確認できず、投稿者による報告です。独立した再現・実測は未確認です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138575908550422727"]
fetched_at: "2027-01-01T09:30:23.441026+00:00"
---

# NPBehave

## 出来ること

- Unityでコードからビヘイビアツリーを定義するイベント駆動型ライブラリ。ブラックボードの値をServiceで更新し、BlackboardConditionなどで変更を監視する例がREADMEにあります。可視エディターによる編集には対応しないとREADMEに記載されています。

## 目的・背景

- READMEでは、イベント駆動型ツリーは毎フレームrootから再走査せず、必要なときに探索を続ける設計と説明されています。軽量・高速・シンプルで、拡張しやすいことを目指すとしています。性能比較値はREADMEに記載がありません。

## 依存関係

- READMEに記載された導入方法は、NPBehaveフォルダーをUnityプロジェクトへ配置する方法です。追加の依存関係は添付READMEから確認できません。

## 実行条件

- Unityプロジェクトへの配置が必要です。対応Unityバージョンや追加の実行環境条件は添付READMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallationに従い、NPBehaveフォルダーをUnityプロジェクトへ配置します。C#のMonoBehaviour内でRootとノードを構築し、behaviorTree.Start()を呼び出します。イベント駆動の例ではServiceでブラックボードの値を更新し、BlackboardConditionでその値を監視します。

## 変更履歴

- 2027-01-01: 初回登録

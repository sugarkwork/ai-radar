---
name: "com.bananaparty.behaviortree"
genre: "other"
url: "https://github.com/forcepusher/com.bananaparty.behaviortree"
repo: "forcepusher/com.bananaparty.behaviortree"
license: "MIT"
stars: 52
language: "C#"
created: "2021-12-29"
updated: "2026-03-02"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 162
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるtick性能・勝率の比較値は、添付READMEでは確認できない。READMEの案内する最小Unityバージョンはpackage.json参照だが、package.jsonの内容は未確認。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138575908550422727"]
fetched_at: "2027-01-01T09:29:11.931808+00:00"
---

# com.bananaparty.behaviortree

## 出来ること

- コードで構築するクロスプラットフォームのBehavior Treeライブラリ。Unity Engineを参照しないため、通常のC#プロジェクトでも利用できるとREADMEに記載されています。ReactiveSequenceとReactiveSelectorでは毎フレーム全ノードを再評価し、実行状態はビルド内でツリー全体をテキスト表示できます。

## 目的・背景

- READMEは、OOPとBehavior Treeの知識がある利用者向けと説明しています。ツリーはネストしたコンストラクターで組み立てます。アクションと条件の分離やBlackboardの仕組みはなく、必要なクラスまたはインターフェースをコンストラクター経由で渡します。

## 依存関係

- READMEの導入手順では、事前にstandalone Gitをインストールするよう案内しています。サンプルはなく、Testsフォルダーを参照するよう記載されています。

## 実行条件

- READMEによるとUnity Engineに依存せず通常のC#プロジェクトでも使用できます。必要なUnityの最小バージョンはpackage.jsonに記載されているとのことですが、そのファイル内容は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UnityのWindow → Package Managerを開き、左上の「+」から「Add package from git URL...」を選択して、`https://github.com/forcepusher/com.bananaparty.behaviortree.git#6.2.0`を入力します。

## 変更履歴

- 2027-01-01: 初回登録

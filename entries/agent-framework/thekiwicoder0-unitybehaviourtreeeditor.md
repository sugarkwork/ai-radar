---
name: "Behaviour Tree Editor"
genre: "agent-framework"
url: "https://github.com/thekiwicoder0/UnityBehaviourTreeEditor"
flags: ["unverified"]
risk_notes: "投稿にあるTick性能・勝率の比較値と「Sequencerがステップを忘れる」という報告は、添付READMEでは確認できないため未確認。"
repo: "thekiwicoder0/UnityBehaviourTreeEditor"
stars: 333
forks: 64
open_issues: 7
size_kb: 5739
language: "C#"
created: "2022-06-02"
updated: "2026-05-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138575908550422727"]
fetched_at: "2027-01-01T09:30:08.349302+00:00"
---

# Behaviour Tree Editor

## 出来ること

- Unity上で行動木を作成・編集するパッケージ。Action、Composite、Decoratorノードを組み合わせられ、Sequencer、Selector、Parallel、Timeoutなどが用意されている。独自ノードはActionNode、CompositeNode、DecoratorNodeを継承したC#スクリプトとして作成できる。

## 目的・背景

- 行動木のノードを組み合わせてエージェントの振る舞いを構成する。READMEでは、Actionノードを小さく作るとツリー間で再利用しやすいと説明している。

## 依存関係

- Unity Package ManagerからGit URLで導入する。READMEはGitの実行ファイルが見つからない場合にGitのインストールが必要と説明している。

## 実行条件

- README記載の最低対応バージョンはUnity 2023.2。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- UnityのPackage Managerで「Add Package From git URL」を選び、https://github.com/thekiwicoder0/UnityBehaviourTreeEditor.git を入力して導入する。初回起動時の案内から既存ツリーを選ぶか、新しいツリーを作成する。エディターは「Window → AI → BehaviourTree...」から開く。

## 変更履歴

- 2027-01-01: 初回登録

---
name: "Agent Mesh"
genre: "agent-framework"
url: "https://github.com/google/agentmesh"
repo: "google/agentmesh"
license: "Apache-2.0"
stars: 1999
language: "Go"
created: "2026-04-21"
updated: "2026-12-26"
forks: 278
open_issues: 39
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 152439
archived: false
flags: ["unverified"]
risk_notes: "READMEはpre-1.0と記載。Googleの公式サポート対象ではない。READMEに明記された用途・機能の記述を掲載しており、独立した実機検証は行っていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Karloeb0/status/2136718663910674908"]
fetched_at: "2026-12-26T23:12:56.931072+00:00"
---

# Agent Mesh

## 出来ること

- エージェントの隣で動くノードを通じて、ツールやモデルをネットワークに公開し、他ノードが公開したサービスを検索・呼び出しできます。ノードのID検証と、サービス名に基づくアクセス許可を備えるとREADMEは説明しています。ローカルLLMゲートウェイとしての単独利用も案内されています。

## 目的・背景

- ノード間でツール・モデルを共有し、エージェントやサービスが別ノードの機能を利用できるプライベートネットワークを提供するプロジェクトです。READMEでは、接続可能な場合はノード同士が直接接続し、難しい場合はリレーを使うと説明しています。

## 依存関係

- READMEは開発用コンテナにGo、Node、PythonのツールチェーンとDockerが含まれると記載しています。利用時の必須依存関係一覧はREADME本文から確認できません。

## 実行条件

- READMEにはmacOS、Linux、Windows向けの導入方法が記載されています。ローカルLLMゲートウェイはメッシュへの参加なしでも使えると説明されています。OSごとの導入手順や対応条件はREADMEを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例では、インストール後に `agentmesh-node init --service` で初期化し、`agentmesh-node wrap -- agy` のようにエージェントCLIを起動します。メッシュへ参加する例は `agentmesh-node join <control-plane-url>` です。

## 変更履歴

- 2026-12-26: 初回登録

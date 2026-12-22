---
name: "Agent2Agent (A2A) Protocol"
genre: "agent-framework"
url: "https://github.com/a2aproject/A2A"
repo: "a2aproject/A2A"
stars: 27026
forks: 2764
open_issues: 413
size_kb: 37673
language: "Shell"
created: "2025-03-25"
updated: "2026-12-16"
archived: false
license: "Apache-2.0"
commits_30d: 14
commits_90d: 50
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134559931152163048"]
fetched_at: "2026-12-21T07:12:16.321580+00:00"
---

# Agent2Agent (A2A) Protocol

## 出来ること

- READMEによると、異なるフレームワークのエージェント間で能力を発見し、テキスト・ファイル・JSONを交換できる。HTTP(S)上のJSON-RPC 2.0、SSE、非同期プッシュ通知をサポートすると説明されている。動作・再現性は未検証。

## 目的・背景

- 別々のサーバーで動くエージェントが、内部状態や独自ツールを公開せずに協調するための共通プロトコル。Agent Cardsで能力と接続情報を共有する。

## 依存関係

- 利用する言語に応じてPython、Go、JavaScript、Java、.NET、RustのSDKを選択できる。各SDK固有の依存バージョンは添付READMEでは不明。

## 実行条件

- HTTP(S)通信を利用する。SDKごとの導入方法はREADMEに記載。OSやランタイムの最低バージョンは添付READMEでは不明。ライセンスはApache-2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://a2a-protocol.org/latest/specification/ で仕様を確認する。
2. Pythonの場合はREADME記載の `pip install a2a-sdk` でSDKを導入する。
3. https://github.com/a2aproject/a2a-samples のサンプルを参照して実装を進める。導入コマンド以降の具体的な起動手順は添付READMEには記載されていない。

## 変更履歴

- 2026-12-22: 初回登録

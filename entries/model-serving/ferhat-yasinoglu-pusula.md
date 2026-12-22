---
name: "Pusula"
genre: "model-serving"
url: "https://github.com/Ferhat-Yasinoglu/pusula"
flags: ["unverified"]
risk_notes: "READMEの対応プロバイダー数、無料枠の規模、圧縮による節約率などは作者の記載であり、独立確認していない。実際の無料枠や利用可否はプロバイダーの条件に依存する。"
repo: "Ferhat-Yasinoglu/pusula"
stars: 27
forks: 0
open_issues: 12
size_kb: 162004
language: "TypeScript"
created: "2026-10-20"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 70
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/beautysheep1/status/2135044624842682838"]
fetched_at: "2026-12-22T02:32:53.988043+00:00"
---

# Pusula

## 出来ること

- READMEによると、Pusulaは複数のAIプロバイダーを単一のOpenAI互換エンドポイントにまとめ、リクエストのルーティングやフォールバックを行うローカルゲートウェイ。ダッシュボードでプロバイダー、接続情報、利用状況などを管理できると説明されている。

## 目的・背景

- 既存のCLIやエディターの接続先をPusulaに向け、複数プロバイダーを一つのエンドポイントから利用することを目的としている。プロバイダー数や無料枠の規模に関する数値はREADMEにある作者の説明。

## 依存関係

- READMEのクイックスタートではNode.js 22.22.2以降（22.x、または24.xから26.x）を実行条件としている。

## 実行条件

- README記載の起動方法は `npx pusula`。グローバルインストールする場合は `npm install -g pusula` の後に `pusula` を実行する。起動後にプロバイダーを接続し、クライアント用APIキーを作成して、クライアントのbase URLをPusulaに設定する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22.22.2以降を用意し、`npx pusula` を実行する。2. ダッシュボードでプロバイダーをOAuth、APIキー、または無料枠から接続し、Endpointsでクライアント用APIキーを作る。3. 利用するCLIやエディターのbase URLをPusulaに設定し、モデル名に `auto` または作成したcombo名を指定する。これらは公式README掲載の手順で、実用性・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録

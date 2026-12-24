---
name: "mechflow"
genre: "mcp-server"
url: "https://github.com/Yalton/mechflow"
repo: "Yalton/mechflow"
license: "MIT"
stars: 19
language: "TypeScript"
created: "2026-11-01"
updated: "2026-12-14"
forks: 5
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 7
size_kb: 646
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/xulijian1994/status/2135637682143547488"]
fetched_at: "2026-12-24T11:15:57.325510+00:00"
---

# mechflow

## 出来ること

- YAMLでゲーム経済モデルやメカニクスマップを記述し、ローカルWebアプリでグラフとして確認できる。READMEによると、フィードバックループ、ボトルネック、サブシステム間の結合、未接続の相互作用候補などを分析できる。経済モデルのステップ実行・一括実行や、モンテカルロシミュレーション、境界値探索、戦略の組み合わせの検査にも対応する。MCPサーバー経由でエージェントからモデルの読み書き、分析、シミュレーション、探索を利用できる。

## 目的・背景

- ゲーム経済と相互作用するメカニクスを一つのYAML形式でモデル化し、設計上の循環、偏り、相互作用の不足、バランスを分析するためのツール。READMEでは経済モデルとシミュレーションの基礎としてMachinationsおよびMicro-Machinationsを挙げ、仕様との差異はシミュレーション意味論の文書で説明するとしている。機能や検出内容はREADMEの説明に基づき、独立した実機検証は行っていない。

## 依存関係

- README記載のQuick StartではNode.js 22以降とpnpm 9が必要。Docker Composeでの起動方法も記載されている。

## 実行条件

- Quick Startではリポジトリをcloneして依存関係をインストールし、各パッケージをビルド後、`node packages/server/dist/bin.js --models models`で起動する。サーバーは127.0.0.1で待ち受け、READMEは自分のマシンでの利用を想定していると説明する。MCPサーバーはビルド後にクライアントへ登録して利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以降とpnpm 9を用意する。2. `git clone https://github.com/Yalton/mechflow.git`で取得し、リポジトリ内で`pnpm install`、`pnpm -r build`を実行する。3. `node packages/server/dist/bin.js --models models`で起動し、ブラウザーでモデルを選ぶ。READMEにはDocker Composeによる起動手順と、Claude CodeなどへのMCPサーバー登録例もある。

## 変更履歴

- 2026-12-24: 初回登録

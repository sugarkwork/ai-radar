---
name: "Buzz"
genre: "agent-framework"
url: "https://github.com/block/buzz"
repo: "block/buzz"
stars: 38158
forks: 4983
open_issues: 2437
size_kb: 738726
language: "Rust"
created: "2026-03-06"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/RoundtableSpace/status/2121902276306468961"]
fetched_at: "2026-12-18T13:23:03.861072+00:00"
---

# Buzz

## 出来ること

- 公式READMEでは、Buzzを人とAIエージェントが同じルームを共有するセルフホスト型ワークスペースと説明しています。メッセージやワークフロー、レビュー承認、Gitイベントを署名付きイベントとして扱い、エージェントは独自の鍵・チャンネル所属・監査履歴を持つとしています。デスクトップアプリは別リポジトリ（block/buzz-app）にあります。これらはREADMEの説明であり、ここでは実機検証していません。

## 目的・背景

- READMEは、会話、パッチ、ワークフロー実行、承認などを同じイベントログと検索の中で扱い、チームの作業記録を一つの場所にまとめる構想を示しています。

## 依存関係

- ソースからのローカル起動にはDockerとHermitが必要です。READMEは代替としてRust 1.88以降、Node 24以降、pnpm 10以降、justも挙げています。

## 実行条件

- README記載の開発用クイックスタートは、リポジトリをcloneし、Hermit環境を有効化して `just setup && just build` を実行します。起動時は再度Hermit環境を有効化し、`just relay` を実行します。リレーは `ws://localhost:3000` で利用すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/block/buzz.git && cd buzz
. ./bin/activate-hermit
just setup && just build
. ./bin/activate-hermit
just relay
```
READMEによると、`just setup` は必要な場合に `.env.example` を `.env` へコピーし、Hermit経由で必要ツールを取得してDockerサービスとマイグレーションを開始します。上記はローカル開発用リレーの手順です。

## 変更履歴

- 2026-12-18: 初回登録

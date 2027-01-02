---
name: "My Virtual World"
genre: "agent-framework"
url: "https://github.com/eliautobot/my-virtual-world"
repo: "eliautobot/my-virtual-world"
license: "unknown"
stars: 146
language: "JavaScript"
created: "2026-06-13"
updated: "2026-12-21"
forks: 24
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 43
size_kb: 1184274
archived: false
flags: ["unverified"]
risk_notes: "ソフトウェアはPolyForm Noncommercial License 1.0.0。商用利用には別途書面によるライセンスが必要とREADMEに記載。クリエイティブ素材は別ライセンス（CC BY-NC-SA 4.0）。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130157926346346811"]
fetched_at: "2027-01-02T03:36:44.848513+00:00"
---

# My Virtual World

## 出来ること

- ブラウザー上で、自分がホストする3D都市を運営し、OpenClawやHermesなどのエージェントを接続したり、AIモデルを使うエージェントを作成したりできる。READMEでは、住民としてのエージェント、活動予定や仕事、会話、Agent Studio、建築・家具配置などを紹介している。

## 目的・背景

- ユーザーとAIエージェントが同じ3D都市で活動する環境を提供するプロジェクト。READMEはエージェントの活動選択や日程計画、支出ルール内での問題対応を機能として説明している。

## 依存関係

- READMEに記載のネイティブ実行条件はNode.js 24.7以上。エージェント利用にはモデル提供者のAPIキー、ローカルモデルサーバー、または既存のエージェントプラットフォームが必要。

## 実行条件

- Docker（Windows、macOS、Linux）またはNode.js 24.7以上で実行できる。約1 GBの空きメモリー、WebGL 2対応のモダンブラウザーが必要とREADMEに記載。インターネットから、またはChatGPT・ClaudeなどのAIアプリから接続する場合は、証明書付きリバースプロキシ経由のHTTPSが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker手順は、リポジトリをcloneしてディレクトリへ移動し、`docker compose up -d`を実行する。その後`docker compose logs app`で初回セットアップコードを確認し、ブラウザーでセットアップを行う。ネイティブ実行は`npm ci`の後、`MVW_KEY_FILE="$HOME/.config/my-virtual-world/secret.key" npm start`。

## 変更履歴

- 2027-01-02: 初回登録

---
name: "MUSE2API"
genre: "model-serving"
url: "https://github.com/czg86389-hub/muse2api"
repo: "czg86389-hub/muse2api"
license: "MIT"
stars: 1596
language: "Python"
created: "2026-09-25"
updated: "2026-11-19"
forks: 449
open_issues: 14
commits_30d: 31
commit_cadence: "daily"
commits_90d: 79
size_kb: 237
archived: false
flags: ["unverified"]
risk_notes: "该项目依赖 muse.ai 上游服务和有效账号会话；上游额度、权限及服务状态可能影响调用。README 中关于响应速度、并发和生成效果的描述是项目方陈述，未经独立验证。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/777iiikk/status/2124840519985701347"]
fetched_at: "2026-11-24T01:27:14.046500+00:00"
---

# MUSE2API

> 出典の確認日時: 2026-11-24 01:26 UTC ～ 2026-11-24 01:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、muse.ai の機能を OpenAI 互換 REST API として提供し、Chat Completions と Responses によるテキスト対話、画像生成・編集、動画生成を利用できます。動画はタスク作成と状態確認を行う非同期 API に対応し、生成メディアを保存するエンドポイントも備えます。プロジェクトは多アカウント管理、ブラウザー拡張によるログイン状態のインポート、Web 管理画面も記載しています。これらの機能説明や性能値はREADME上のプロジェクト説明であり、独立検証ではありません。

## 目的・背景

- muse.ai のウェブ機能を、OpenAI 互換 API を通じて利用できるようにするプロジェクトです。READMEは無頭ブラウザー、CDP、WebSocket トンネル、セッション管理を実装上の仕組みとして説明しています。

## 依存関係

- READMEの記載では、Python 3.10以降、FastAPI 0.115以降を使用します。Docker Composeによる起動方法があり、手動デプロイでは Chromium、FFmpeg、Python関連パッケージをインストールします。

## 実行条件

- READMEの手動デプロイ手順は Ubuntu / Debian を対象とし、muse.ai のアカウントと有効なセッションのインポートを案内しています。Docker Composeでも起動でき、管理画面用の MUSE2API_KEY を設定できます。アカウントの利用可否や上流サービスの制限は別途影響します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の Docker Compose 手順: リポジトリを clone してディレクトリに移動し、必要に応じて .env.example を .env にコピーして MUSE2API_KEY を設定し、`docker compose up -d` を実行します。続いて `http://<サーバーIP>:18610/admin?key=<MUSE2API_KEY>` を開き、READMEの案内に沿って muse.ai のログイン状態をインポートします。

## 変更履歴

- 2026-12-05: 初回登録

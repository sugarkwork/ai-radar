---
name: "CosmoEdge"
genre: "model-serving"
url: "https://github.com/cosmo-wander-ai/cosmo-edge"
flags: ["unverified"]
risk_notes: "投稿の「29種のシーンテンプレート」「プロンプトによる新規対象検出」「ごみ箱や消防柜の状態判定」について、添付README内では個別の根拠を確認できません。READMEに記載された製品機能と、投稿者の説明を区別してください。"
repo: "cosmo-wander-ai/cosmo-edge"
stars: 2761
forks: 394
open_issues: 17
size_kb: 284377
language: "C"
created: "2026-06-09"
updated: "2026-12-31"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Chenfacai0/status/2126576324407918854"]
fetched_at: "2027-01-02T09:32:35.335361+00:00"
---

# CosmoEdge

## 出来ること

- 公式READMEは、動画解析、VLM、イベントワークフローを扱うC++エッジAIエンジンとして説明しています。モデルの取り込み、ビジュアルなオーケストレーション、アラーム、イベント配信を含むアプリケーション層があると記載されています。

## 目的・背景

- 動画AIモデルをエッジアプリケーションとして展開し、複数の対象プラットフォームで一貫したオーケストレーション体験を提供することがREADMEに示された目的です。プラットフォームごとにランタイム、ビルド方法、モデル成果物が異なると説明されています。

## 依存関係

- x86のクイックスタートではGitとDockerが必要とされています。WindowsではDocker DesktopのLinuxコンテナーモードを使用します。

## 実行条件

- READMEにはx86 Linux、Windows、Apple Silicon macOSのDocker経路と、Sophon BM1688/CV186X、Rockchip RK3576/RV1126Bなどのプラットフォームが記載されています。各プラットフォームで推論バックエンドとモデル成果物が異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- x86 Linuxではリポジトリのルートで `./scripts/docker-compose.sh -f docker-compose.x86.yml up -d --build` を実行します。Windows x86_64では `docker compose -f docker-compose.x86.windows.yml up -d --build` を実行します。安定版v1.2.0を使う場合は、READMEに記載のリリースパッケージを選ぶか、v1.2.0タグをチェックアウトしてその版の手順に従います。

## 変更履歴

- 2027-01-02: 初回登録

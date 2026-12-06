---
name: "ArcReel"
genre: "video-gen"
url: "https://github.com/ArcReel/ArcReel"
repo: "ArcReel/ArcReel"
license: "AGPL-3.0"
stars: 7238
language: "Python"
created: "2026-02-07"
updated: "2026-12-06"
forks: 1431
open_issues: 93
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 252095
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は小説を投入すれば全工程が自動で進み、人手が不要と主張する。READMEは、旁白・解説やストーリー演出では脚本計画を確認し、生成内容をレビュー・変更・再生成できると説明している。 投稿は完全自動で人手が不要と述べていますが、READMEでは制作段階の確認・修正・再生成を案内しています。README記載の機能・手順は実機で未検証です。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/haoge6699/status/2129311346055381463"]
fetched_at: "2026-12-06T20:40:08.894517+00:00"
---

# ArcReel

## 出来ること

- 公式READMEによると、ArcReelは小説・完成脚本・商品素材を短編動画にする自ホスト型AI動画制作ワークスペースです。旁白・解説、ストーリー演出、広告・短編に対応し、生成素材を確認・編集・再生成して、動画または剪映用ドラフトとして出力できます。

## 目的・背景

- キャラクター、シーン、小道具の参照素材をショット間で再利用し、生成履歴を比較・ロールバックしながら制作する用途をREADMEは説明しています。投稿の「人手を介さず完全自動」という説明はREADMEと一致しません。READMEでは、旁白・解説やストーリー演出は脚本計画を確認し、生成内容をレビュー・変更できるとしています。

## 依存関係

- DockerとDocker Composeが必要です。ログイン後、ArcReel Agentとテキスト・画像・動画などの生成機能を設定します。個別の生成プロバイダーや追加依存関係はREADMEの記載だけでは特定できません。

## 実行条件

- README記載の手順ではDockerとDocker Composeを用意し、リポジトリの`deploy`ディレクトリでComposeを起動します。デフォルト設定はポート1241をホストの全ネットワークインターフェースに公開します。外部から接続する場合は認証を設定し、HTTPSリバースプロキシ、VPNまたはセキュアトンネルを使うようREADMEは案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/ArcReel/ArcReel.git`、`cd ArcReel/deploy`、`cp .env.example .env`、`docker compose up -d`。起動後にブラウザーからアクセスして`admin`でログインします。`AUTH_PASSWORD`が空なら初回起動時にランダムなパスワードが生成され、`deploy/.env`に書き戻されるとREADMEにあります。ログイン後、設定画面でAgentと生成機能を設定します。

## 変更履歴

- 2026-12-06: 初回登録

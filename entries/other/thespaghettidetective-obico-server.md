---
name: "Obico Server"
genre: "other"
url: "https://github.com/TheSpaghettiDetective/obico-server"
repo: "TheSpaghettiDetective/obico-server"
license: "AGPL-3.0"
stars: 1972
language: "Python"
created: "2019-01-02"
updated: "2026-12-28"
forks: 365
open_issues: 145
commits_30d: 36
commit_cadence: "daily"
commits_90d: 100
size_kb: 306252
archived: false
flags: ["unverified"]
risk_notes: "READMEには任意の「過去10年以内のPC」で動くとの説明がありますが、具体的な必要スペックはこのREADME内で確認できません。メール通知にはSMTPアクセス可能なアカウントが必要です。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/hsianghui/status/2138115311115415763"]
fetched_at: "2026-12-30T10:14:00.106550+00:00"
---

# Obico Server

## 出来ること

- 3Dプリンターのウェブカメラ画像をAIで確認し、スパゲッティ状の失敗やベッドから外れた部品などを検出した際に通知し、印刷を一時停止できます。ブラウザーまたはObicoアプリからの遠隔監視・操作、メール、Telegram、Discord、Slackなどの通知にも対応するとREADMEは説明しています。OctoPrintまたはKlipper経由でプリンターを接続します。これらはREADMEに記載された機能で、独立した動作検証はしていません。

## 目的・背景

- Obico Server全体を手元のコンピューターで動かし、3Dプリント失敗検知と遠隔監視をセルフホストするためのリポジトリです。

## 依存関係

- READMEの導入要件はDocker、Docker Compose V2.0以上、Gitです。メール通知を使う場合はSMTPアクセスが有効なメールアカウントも必要です。

## 実行条件

- READMEはPCでの実行を案内し、GPUなしでも動作すると説明しています。LinuxホストではNVIDIA CUDAとIntel OpenVINOによる高速化をサポートし、RK3588 NPU向けには別のイメージビルドとCompose設定を記載しています。OS別コマンドはLinux、Mac、Windowsについて示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone -b release https://github.com/TheSpaghettiDetective/obico-server.git` でreleaseブランチを取得し、Linuxでは `cd obico-server && sudo docker compose up -d`、Macでは `cd obico-server && docker-compose up -d`、Windowsでは `cd obico-server; docker-compose up -d` を実行します。初回起動にはREADMEによると15〜30分かかります。別ホストで動かす場合はDjangoサイト設定が必要です。

## 変更履歴

- 2026-12-30: 初回登録

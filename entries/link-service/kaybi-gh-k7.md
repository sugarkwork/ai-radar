---
name: "K7"
genre: "link-service"
url: "https://github.com/kaybi-gh/K7"
repo: "kaybi-gh/K7"
license: "AGPL-3.0"
stars: 365
language: "C#"
created: "2026-07-05"
updated: "2026-12-14"
forks: 22
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 93126
archived: false
flags: ["unverified"]
risk_notes: "MacとiOSは未テスト、Linuxクライアントは実験的とREADMEに記載。投稿にある「FFmpegトランスコード」はREADMEの本文で確認できたが、ハードウェアアクセラレーションの対応条件は不明。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ruyi3699/status/2121611862769037348"]
fetched_at: "2026-12-15T17:29:06.655281+00:00"
---

# K7

## 出来ること

- 映画・シリーズ・音楽のライブラリを管理するセルフホスト型メディアサーバー。公式READMEは、友人のサーバーと連携して相手のライブラリを閲覧・ストリーミングできること、Docker ComposeまたはHelmで導入できること、再生時のトランスコードや各種クライアントを挙げている。

## 目的・背景

- 作者は、自宅の棚のようにメディアを手元で管理する体験を目指したと説明している。

## 依存関係

- Docker ComposeのクイックスタートではPostgresを利用する。READMEはFFmpegをトランスコードとメディア処理の依存先として謝辞に記載している。

## 実行条件

- 公式README記載のDocker手順: `.env.example`を`.env`にコピーし、`POSTGRES_PASSWORD`を設定してから`docker compose up -d`を実行する。初回セットアップを完了する。READMEによれば、クライアントはWeb、Androidスマートフォン・TV、Windowsに対応し、Linuxは実験的、MacとiOSは未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `.env.example`を`.env`にコピーする。
2. `.env`の`POSTGRES_PASSWORD`を設定する。
3. `docker compose up -d`を実行する。イメージは`ghcr.io/kaybi-gh/k7:latest`から取得される。
4. ブラウザーでサーバーを開き、初回セットアップを完了する。

## 変更履歴

- 2026-12-15: 初回登録

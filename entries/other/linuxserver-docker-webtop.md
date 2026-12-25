---
name: "Webtop"
genre: "other"
url: "https://github.com/linuxserver/docker-webtop"
repo: "linuxserver/docker-webtop"
stars: 4586
forks: 397
open_issues: 4
size_kb: 20078
language: "Dockerfile"
created: "2021-04-20"
updated: "2026-12-25"
archived: false
license: "GPL-3.0"
commits_30d: 12
commits_90d: 32
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136431181214175411"]
fetched_at: "2026-12-25T23:25:38.597093+00:00"
---

# Webtop

## 出来ること

- Alpine、Ubuntu、Fedora、Arch ベースのコンテナにデスクトップ環境を含み、Webブラウザーからアクセスできます。READMEでは複数のデスクトップ環境とバージョンタグが案内されています。

## 目的・背景

- デスクトップまたは単一アプリケーションをWebブラウザーへストリーミングする LinuxServer.io の Selkies 基盤を利用します。

## 依存関係

- Dockerコンテナとして起動します。READMEの最小例では共有メモリを1GBに設定し、ポート3001を公開しています。

## 実行条件

- READMEには x86-64 と arm64 の対応が記載されています。既定で自己署名証明書を使うため、アクセスはHTTPSで、初回に証明書警告を受け入れる手順が案内されています。GPUは任意と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の最小起動例: `docker run --rm -it --shm-size=1gb -p 3001:3001 lscr.io/linuxserver/webtop:latest bash`。起動後、ブラウザーでHTTPS接続します。末尾の `bash` はコンテナ内のシェルを開き、`ctrl+d` で終了します。

## 変更履歴

- 2026-12-25: 初回登録

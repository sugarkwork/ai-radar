---
name: "Thrivima"
genre: "other"
url: "https://github.com/Thrivima-Labs/thrivima"
flags: ["unverified"]
risk_notes: "機能・互換性・精度に関する記述はREADME上の作者の説明で、独立検証はしていない。READMEの実行手順には初回にDockerイメージのビルドが必要とある。"
repo: "Thrivima-Labs/thrivima"
stars: 18
forks: 2
open_issues: 0
size_kb: 25735
language: "TypeScript"
created: "2026-12-15"
updated: "2026-12-31"
archived: false
license: "Apache-2.0"
commits_30d: 62
commits_90d: 62
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2138734343996743717"]
fetched_at: "2027-01-01T03:54:01.345505+00:00"
---

# Thrivima

## 出来ること

- READMEによると、制約付きスケッチから押し出し、回転、スイープ、ロフト等で部品を設計できる。OpenSCADインタープリターでコードをプレビューし、パラメーター用スライダーを操作する機能や、AIアシスタントおよびMCPサーバー経由での操作も説明されている。

## 目的・背景

- READMEでは、実製造を想定した部品設計用CADとして紹介されている。

## 依存関係

- README記載のローカル実行手順ではDockerを使用し、最初にOCCTジオメトリエンジンのDockerイメージをビルドする。

## 実行条件

- READMEはWindows 10/11、macOS、Linuxを案内し、ローカル実行の目安としてメモリ約8 GB、空き容量20 GB、初回セットアップ時のインターネット接続を挙げている。ブラウザー版とデスクトップ版も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのローカル実行手順: Dockerをインストールし、リポジトリを取得して展開する。リポジトリのフォルダーで `docker build -f deploy/docker/occt.Dockerfile -t graphicad-occt:7.9.3-p1 deploy/docker` を実行し、続けて `docker compose -f deploy/docker/docker-compose.yml up -d` を実行する。起動後にブラウザーでローカルのアプリを開く。

## 変更履歴

- 2027-01-01: 初回登録

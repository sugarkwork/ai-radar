---
name: "Motty"
genre: "other"
url: "https://github.com/t8y2/motty"
repo: "t8y2/motty"
license: "Apache-2.0"
stars: 5693
language: "Go"
created: "2026-10-22"
updated: "2026-12-27"
forks: 539
open_issues: 750
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 63790
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べるAI AgentのMCP連携、端末コンテキストの読み取り、許可後のコマンド実行は、提供されたREADME本文では確認できない。AI機能の詳細、実用性、再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2131723822625898545"]
fetched_at: "2026-12-27T09:34:45.117296+00:00"
---

# Motty

## 出来ること

- 公式READMEは、SSH端末、SFTPパネル、ポート転送、VNC/RDPリモートデスクトップ、AIアシスタントを一つのウィンドウにまとめるデスクトップSSHクライアントと説明している。Dockerで動くブラウザ版も記載されている。READMEの説明に基づく機能紹介で、個別の動作を独立検証したものではない。

## 目的・背景

- 端末セッション中にファイル操作やリモート画面表示のため別アプリへ移る手間を減らし、端末と関連機能を同じ画面で扱うことを目的としている。これはREADMEの説明。

## 依存関係

- 提供されたREADME本文から、実行時の依存関係は確認できない。

## 実行条件

- READMEにはmacOS、Windows、Linux向けパッケージとDockerのブラウザ版が記載されている。WindowsパッケージはWindows 8またはWindows Server 2012以降、ローカル端末機能はWindows 10 version 1809以降が必要とされる。Docker版はamd64とarm64向けイメージが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ版は公式READMEからリリースページへ進み、利用環境に合うパッケージを選ぶ。Docker版はREADME記載の例で `t8y2/motty-web:latest` を起動し、ポート8090を公開してブラウザから利用する。Docker利用時はREADMEがTLSの前段配置と `MOTTY_SECURE_COOKIES=1` の設定を案内している。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "StradaOS"
genre: "other"
url: "https://github.com/lordnordic-debug/StradaOS"
repo: "lordnordic-debug/StradaOS"
license: "GPL-3.0"
stars: 1492
language: "Java"
created: "2026-11-04"
updated: "2026-12-27"
forks: 179
open_issues: 52
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2627347
archived: false
flags: ["unverified"]
risk_notes: "READMEにはGPL-3.0と表示されているが、添付内容にLICENSE本文は含まれないため、ライセンス条項の詳細は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2137189507439247482"]
fetched_at: "2026-12-27T20:46:47.350870+00:00"
---

# StradaOS

## 出来ること

- Android車載画面向けのホーム画面アプリ。READMEは、OpenStreetMapの国別地図をダウンロードしてオフライン利用できるナビゲーション、音声案内・代替ルート・3D表示・再計算、OBD-II ELM327経由のエンジン情報表示、音楽操作、GPS速度計、テーマ、設定バックアップを挙げている。StradaOS Linkでは、Wi-Fi経由でAndroidスマートフォンの画面を車載画面へ映す手順も説明されている。これらはREADMEに記載された機能であり、独立した実機検証はしていない。

## 目的・背景

- READMEによると、Android 4系で動作する古い車載画面の再活用を目的に開発され、現行の画面でも利用できるとしている。アプリはシステムを書き換えず通常のアプリとしてインストールでき、不要なら削除できると説明されている。

## 依存関係

- READMEでは、OBD-II情報表示にELM327スキャナー（Bluetooth、Wi-Fi、USB）を使用すると説明。オフラインナビゲーション用にはOpenStreetMapの地図をダウンロードする。StradaOS Linkは車載画面とスマートフォンをWi-Fiで接続する手順を記載している。

## 実行条件

- READMEの記載ではAndroid 4.1以降に対応。Google Playまたは公式GitHub Releasesから入手できる。StradaOS Linkを使うスマートフォン側はAndroid 5以降とされる。READMEは14言語対応として日本語を含めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、Google PlayまたはGitHub ReleasesからStradaOSをインストールする。StradaOS Linkを利用する場合は、車載画面にStradaOS、スマートフォンにStradaOS Linkをインストールし、車載画面をスマートフォンのWi-Fiアクセスポイントへ接続して、Linkアプリの「Comenzar」から車載画面を選ぶ。

## 変更履歴

- 2026-12-27: 初回登録

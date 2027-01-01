---
name: "Phosphor"
genre: "other"
url: "https://github.com/melihkoray/phosphor"
flags: ["unverified"]
risk_notes: "READMEではV2でビルド・テスト済みとされる一方、V1は未確認。導入時は既存ファームウェアが置き換わり、READMEによれば復元できない。日本語UIの対応は記載されていない。"
repo: "melihkoray/phosphor"
stars: 335
forks: 41
open_issues: 22
size_kb: 51582
language: "C++"
created: "2026-11-20"
updated: "2026-12-15"
archived: false
license: "GPL-3.0"
commits_30d: 5
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126375508573356358"]
fetched_at: "2027-01-01T22:04:12.979968+00:00"
---

# Phosphor

## 出来ること

- Waveshare ESP32-S3-Touch-LCD-3.49向けファームウェア。時計、天気、インターネットラジオ、タイマー、常時表示向けのピクセルシーン、3種類のゲーム、小型ツールを備える。画面はVFD、C64風、Amiga風、2600風の4テーマで描画され、タッチや傾きなどに反応する。

## 目的・背景

- 640×172のバー型ディスプレイを、レトロ調のデスク用ガジェットとして使うプロジェクト。

## 依存関係

- 利用にはWaveshare ESP32-S3-Touch-LCD-3.49本体とUSB-Cデータケーブルが必要。READMEには天気情報の取得先としてOpen-Meteo、ラジオ局検索先としてRadio Browserの記載がある。

## 実行条件

- READMEではV2基板でビルド・テスト済み。V1は動作未確認。初回セットアップはChromeまたはEdgeからUSB接続で行う。Wi-Fi設定では2.4 GHzを指定。画面表示言語としてEnglishとTurkishを選択できる。

対応言語: READMEに記載された画面表示言語はEnglishとTurkish。（出典: https://github.com/melihkoray/phosphor）
日本語対応: 画面表示言語として列挙されているのはEnglishとTurkishで、日本語は列挙されていない。READMEの記載範囲では日本語UI対応を確認できない。（出典: https://github.com/melihkoray/phosphor）

## 最短手順

- README記載のインストーラーページをChromeまたはEdgeで開き、USB-Cデータケーブルで基板を接続して「Install Phosphor」を選ぶ。初回起動後、端末が表示するWi-Fiネットワークにスマートフォンで接続し、セットアップ画面で自宅の2.4 GHz Wi-Fiを設定する。

## 変更履歴

- 2027-01-01: 初回登録

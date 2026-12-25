---
name: "小遇 Xiaoyu"
genre: "other"
url: "https://github.com/hsuehly/xiaoyu"
repo: "hsuehly/xiaoyu"
license: "AGPL-3.0"
stars: 937
language: "Dart"
created: "2026-11-13"
updated: "2026-12-02"
forks: 209
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 11
size_kb: 9907
archived: false
flags: ["unverified"]
risk_notes: "内測中。実通話の費用や終了状態はVidu側の記録に依存する。豆包国内版は文字対話と通話中の音色変更に非対応。通話中はアプリを前面に置く必要がある。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2123761746385269144"]
fetched_at: "2026-12-25T23:02:28.294465+00:00"
---

# 小遇 Xiaoyu

## 出来ること

- 外見・設定・音声をカスタマイズしたデジタルヒューマンとのリアルタイム音声・ビデオ通話。写真アップロード、公式形象の選択、人設設定、音色選択、文字対話、分類済みの快捷動作、通話履歴の確認に対応するとREADMEに記載。豆包国内版では文字対話と通話中の音色変更は利用できない。

## 目的・背景

- READMEでは、iOS/Android向けのFlutter製デジタルヒューマン伴走アプリと説明。現在は内測中で、Vidu S2-Avatarリアルタイム版に接続する。

## 依存関係

- 実通話にはViduのリアルタイム呼び出し権限と残高が必要。アプリ内でVidu API Keyを設定・確認する。開発環境の依存条件としてFlutter 3.50.0、Dart 3.14.0を記載。

## 実行条件

- Android 8.0以降、iOS 15以降に対応とREADMEに記載。iOSの未署名IPAはインストール前に利用者自身で再署名が必要。通話にはマイク許可が必要で、通話中はアプリを前面に保つ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/hsuehly/xiaoyu.git`、`cd xiaoyu`、`flutter pub get`、`flutter devices`、`flutter run -d DEVICE_ID`を実行し、DEVICE_IDを検出した端末IDに置き換える。起動後、「我的 → 右上角设置 → 账号设置」でVidu API Keyを設定・確認し、キャラクターと人設、音色を選んで準備完了を待つ。通話開始時に料金を確認してマイクを許可する。

## 変更履歴

- 2026-12-25: 初回登録

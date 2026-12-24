---
name: "Muse Gadget Everywhere"
genre: "other"
url: "https://github.com/hypery11/muse-gadget-everywhere"
repo: "hypery11/muse-gadget-everywhere"
stars: 99
forks: 24
open_issues: 4
size_kb: 4160
language: "Kotlin"
created: "2026-10-04"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/WillyK09174840/status/2136101347883897247"]
fetched_at: "2026-12-24T15:30:03.504820+00:00"
---

# Muse Gadget Everywhere

## 出来ること

- READMEによると、Android端末でアラーム、タイマー、カード表示、Museとの音声・ビデオ通話、チャット、Home Assistant、MQTTなどを利用できます。端末の機能と許可した権限によって使える内容は異なります。

## 目的・背景

- 引き出しにあるタブレットや古いスマートフォン、テレビを、root化せずMuse用端末として再利用するAndroidアプリです。機能説明はリポジトリ作者による記述で、独立した実機検証の結果ではありません。

## 依存関係

- MuseとのペアリングにはMuseアカウント、Museスマートフォンアプリ、SDKトークンが必要です。ペアリングにはBluetooth LEでアドバタイズできる端末が必要とREADMEにあります。

## 実行条件

- READMEはAndroid 7.0以降を案内しています。画面は端末の言語設定に従い、英語、繁體中文、日本語に対応すると記載されています。利用できる機能は端末のハードウェアと付与した権限に依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのDownload欄からAPKを入手して端末にインストールします。テレビではADBを使う手順が案内されています。2. Museなしで試す場合は、アプリで「Start service → Try a card → Show card」を選びます。3. gadgets.muse.aiでSDKトークンを取得し、アプリで「Pair with Muse」を選択します。スマートフォンのMuseアプリでは「Settings → Devices → Add Device」から追加します。Museへの通話可否はアカウントにも依存します。

## 変更履歴

- 2026-12-24: 初回登録

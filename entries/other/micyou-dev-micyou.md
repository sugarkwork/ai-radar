---
name: "MicYou"
genre: "other"
url: "https://github.com/MicYou-Dev/MicYou"
repo: "MicYou-Dev/MicYou"
license: "unknown"
stars: 4796
language: "Rust"
created: "2026-02-10"
updated: "2026-12-22"
forks: 254
open_issues: 19
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 100
size_kb: 80951
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123709936970695134"]
fetched_at: "2026-12-25T18:22:54.438908+00:00"
---

# MicYou

## 出来ること

- スマートフォンをPC用マイクとして使うアプリ。AndroidはWi-FiまたはUSB（ADB）、iOSはWi-FiまたはUSB、モバイルブラウザーはQRコードを使うWeb接続に対応するとREADMEに記載されています。デスクトップサーバーはWindows、Linux、macOS向けで、GUI、CLI、TUIを用意。音声処理パイプラインにはAI・従来型ノイズ抑制、エコーキャンセル、残響除去、イコライザー、増幅、AGC、VADなどを設定できます。

## 目的・背景

- スマートフォンの音声をPCへ送り、通話・ゲーム・配信・録音アプリでマイク入力として使うことを目的としています。READMEではWindowsのSteam Streaming Microphone、LinuxのPipeWire、macOSのBlackHoleを経由する方法を案内しています。

## 依存関係

- README記載の技術構成は、デスクトップがTauri 2、Rust、Vue 3、Vite、Tailwind CSS、AndroidがKotlin、Jetpack Compose、Material 3です。音声処理・通信はRustバックエンドと共有クレートを使用。iOSクライアントは別リポジトリです。

## 実行条件

- デスクトップサーバーはWindows、Linux、macOSに対応。Android・iOSのネイティブアプリ、またはモバイルブラウザーのWebモードを利用できます。AndroidのUSB接続にはUSBデバッグとデータ通信対応ケーブルが必要。iOSのUSB接続はWindowsでiTunesが必要とREADMEに記載されています。音声を各アプリに入力するには、プラットフォームごとの仮想マイク設定が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから利用OS向けデスクトップパッケージとAndroid APKを取得します。iOSはREADME記載の別リポジトリからIPAを取得します。2. Quick Startに従ってプラットフォーム用の仮想マイクを設定します。3. PCとスマートフォンを同じネットワークに接続してWi-Fiを選ぶか、USB接続を設定するか、デスクトップのWebモードで表示したQRコードをスマートフォンのブラウザーで読み取ります。4. ストリーミングを開始し、通話・ゲーム・配信・録音アプリで設定済みの仮想マイクを選択します。

## 変更履歴

- 2026-12-25: 初回登録

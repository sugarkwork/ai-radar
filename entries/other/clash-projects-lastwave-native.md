---
name: "LastWave"
genre: "other"
url: "https://github.com/Clash-Projects/LastWave-Native"
repo: "Clash-Projects/LastWave-Native"
stars: 7670
forks: 312
open_issues: 88
size_kb: 56461
language: "Kotlin"
created: "2026-07-30"
updated: "2026-12-24"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2133710081443143966"]
fetched_at: "2026-12-25T00:53:18.973869+00:00"
---

# LastWave

## 出来ること

- READMEによると、YouTube Musicの再生、バックグラウンド再生、オフラインキャッシュ、同期歌詞に対応する。USB DACの排他出力、AutoEQプリセット、15バンドのパラメトリックEQ、FLACアドオンも紹介されている。音質やビットパーフェクト動作は作者の説明に基づく。

## 目的・背景

- Android向けのネイティブ音楽クライアント。Material 3 ExpressiveとLiquid GlassのUIを採用し、USB DACやヘッドホン向けの音声設定を提供すると作者は説明している。

## 依存関係

- ソースからのビルドにはOpenJDK 17以上、Android SDK API 37、CMake、Android NDKが必要。リリースビルドには署名用キーストアも必要。

## 実行条件

- 公開APKはAndroid 7.0（API 24）以上。ローカルビルドの既定値はminSdk 29。API 24対応のビルドには-PminSdk=24を指定する。Debugビルドには署名キー不要。Releaseビルドでは署名設定が必須。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからAPKを取得してAndroid端末にインストールする。
2. 必要に応じてSettings → Audioを開き、USB DAC排他出力、AutoEQ、Lossless Addonsを設定する。
3. ソースから試す場合はリポジトリを取得し、README記載の環境で `./gradlew assembleDebug` を実行する。

## 変更履歴

- 2026-12-25: 初回登録

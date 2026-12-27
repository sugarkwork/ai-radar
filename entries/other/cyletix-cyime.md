---
name: "CyIME"
genre: "other"
url: "https://github.com/Cyletix/CyIME"
repo: "Cyletix/CyIME"
license: "GPL-3.0"
stars: 3668
language: "Kotlin"
created: "2026-09-22"
updated: "2026-12-27"
forks: 204
open_issues: 539
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 203342
archived: false
flags: ["unverified"]
risk_notes: "投稿者が挙げる双拼の隣接キー誤り訂正の5段階、SenseVoiceでの整句確定、X-ASRへの切替、空格長押し等の個別挙動は、確認できたREADME本文では裏付けられない。READMEに記載された機能・性能の効果は作者の説明で、独立実測ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TH_Ae86/status/2124769921657913426"]
fetched_at: "2026-12-27T09:39:02.992528+00:00"
---

# CyIME

## 出来ること

- CyIMEはRimeエンジンを基盤にしたAndroid入力アプリ。READMEでは中国語入力方式のほか、英語・日本語などのキーボード、手書き、オフライン音声認識、画像からの文字認識、リアルタイム字幕、外観やジェスチャーの設定を案内している。軽量版はモデルを含まず、完全版にはSenseVoice音声モデルなどを内蔵すると説明されている。機能の説明は作者によるもの。

## 目的・背景

- 作者は、オープンソース入力アプリとして入力方式、語彙、補助入力、テーマなどをまとめることを目標に掲げている。CyIMEはXime 2.8.5を基に開発したとREADMEに記載。

## 依存関係

- READMEに記載された技術スタックはKotlin、Jetpack Compose、Material 3、librime（JNI/C++）、ONNX Runtime、sherpa-onnx、OpenCV。

## 実行条件

- Android 9.0（API 28）以上、ARM64端末向け。ビルドにはJDK 17とNDK 29.0.14206865が必要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語入力はローマ字26キーとかなキーボードに対応するとREADMEに記載。手書きは日本語のかな・漢字の連書きを記載。音声は日本語モデルを別途ダウンロードできると記載。（出典: https://github.com/Cyletix/CyIME）

## 最短手順

- 公式GitHub Releasesから軽量版または完全版のAPKを入手してインストールし、Androidのシステム設定でCyIMEを有効化して現在の入力方法に設定する。軽量版は音声・手書き等のモデルを含まず、必要なモデルをアプリ内から取得する方式。完全版はREADME記載のモデルを内蔵する。

## 変更履歴

- 2026-12-27: 初回登録

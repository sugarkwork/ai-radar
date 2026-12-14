---
name: "TensorFold for iPhone"
genre: "model-serving"
url: "https://github.com/ThinkOffApp/tensorfold-iphone"
repo: "ThinkOffApp/tensorfold-iphone"
license: "AGPL-3.0"
stars: 397
language: "Swift"
created: "2026-12-08"
updated: "2026-12-11"
forks: 52
open_issues: 16
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 13990
archived: false
flags: ["unverified"]
risk_notes: "READMEではiPhone 16 Pro Maxのみを実機で試したと記載。1536 MBのエキスパートキャッシュでビルド・実行するには、Apple Developerの有料アカウントと increased-memory-limit entitlement が必要とされる。対応する他のiPhone、記載以外の設定での動作は不明。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/linfeng733/status/2132418481287258526"]
fetched_at: "2026-12-14T11:01:23.355549+00:00"
---

# TensorFold for iPhone

## 出来ること

- 公式READMEによると、Qwen4-35B-A3B-NVFP4をiPhone上で動かすオフライン音声・テキストチャットアプリ。音声認識にはAppleのオンデバイスSFSpeechRecognizer、音声応答にはAVSpeechSynthesizerを使い、回答の読み上げ後に自動でマイクを再開する会話機能を記載している。モデルはアプリ内でダウンロードするか、USB経由でコピーできる。

## 目的・背景

- 35B言語モデル、音声認識、音声応答をiPhone内で実行し、サーバーやクラウド呼び出しを使わない構成をREADMEで説明している。

## 依存関係

- README記載の構成は、TensorFoldエンジンのphone-previewブランチにあるlibtfqwen4.a、AppleのSFSpeechRecognizerとAVSpeechSynthesizer。アプリ側はAGPL-3.0、別リポジトリのTensorFoldエンジンはApache 2.0と記載されている。

## 実行条件

- READMEの前提条件はmacOS、Xcode、iOS SDK。1536 MBのエキスパートキャッシュでビルド・実行する場合、Appleのcom.apple.developer.kernel.increased-memory-limit entitlement（有料Apple Developerアカウント）が必要と記載。実機検証はiPhone 16 Pro Maxのみとのこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにはソースからのビルド項目があるが、提供されたREADME本文は前提条件の途中で終わっており、完全なビルド手順は確認できない。モデルはアプリ内ダウンロードまたはUSB経由でモデルフォルダーをコピーする方法が記載されている。

## 変更履歴

- 2026-12-14: 初回登録

---
name: "Marmalade STT"
genre: "tts-audio"
url: "https://github.com/maxwhipw/marmalade-stt-android"
repo: "maxwhipw/marmalade-stt-android"
license: "Apache-2.0"
stars: 137
language: "Kotlin"
created: "2026-10-11"
updated: "2026-12-23"
forks: 14
open_issues: 38
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 10
size_kb: 75732
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/DejaVuGPT/status/2136381148972405157"]
fetched_at: "2026-12-25T11:00:57.383590+00:00"
---

# Marmalade STT

## 出来ること

- READMEによると、Android上で端末内音声認識を行い、音声入力キーボードおよび他アプリ向けのAndroid音声認識サービスとして利用できます。リアルタイム文字表示（多くのエンジン）、フィラー語除去、数字整形、独自置換、音声ファイルの転写に対応すると説明されています。音声認識は端末内で行い、音声を保存・アップロードしないとREADMEは説明しています。

## 目的・背景

- キーボードから使えるプライベートなオフライン音声入力を提供するプロジェクトです。初回に音声エンジンをダウンロードした後は接続なしで動作するとREADMEに記載されています。

## 依存関係

- READMEには音声エンジンの初回ダウンロードが必要とあります。選択したエンジンはGitHubから取得し、各ファイルを固定SHA-256ハッシュで検証すると説明されています。追加のビルド依存関係は添付READMEの確認範囲では特定できません。

## 実行条件

- Android 9以降。GitHub Releasesから端末に合うAPKを選ぶ場合、READMEは多くの端末にarm64-v8a、古い32-bit端末にarmeabi-v7aを案内しています。音声入力にはマイク権限が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesまたはF-Droidからインストールして起動します。
2. 初回セットアップで話す言語を選び、端末のメモリと速度に応じた推奨エンジンなどを選択してダウンロードします。
3. Androidのキーボード設定で「Marmalade voice typing」を有効にします。
4. 利用するキーボードのマイクキーから入力します。必要に応じてAndroidの音声認識サービスにもMarmalade STTを設定します。
5. 音声終了判定はSmart Turnが既定です。早く止まりすぎる場合は一時停止判定または終了語に変更できます。

## 変更履歴

- 2026-12-25: 初回登録

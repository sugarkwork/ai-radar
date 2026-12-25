---
name: "英语刷题机 Android"
genre: "other"
url: "https://github.com/wssfk12138/android-english-multiple-choice-practice-machine"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はWindowsとAndroidの学習記録同期に言及。READMEでは同一LAN、Windows側ホストの明示的な有効化と口令によるペアリングが必要とされる。無条件の同期として扱わない。 作者によると、6種類のAPIプロトコルはローカル契約とフロントエンドビルドを検証済みだが、実際の各提供元への接続は未確認。内蔵題庫は受験者の回想に基づく整理・ローカル出力であり、公式試験問題の配布ではない。題庫の利用・再配布権はコードのGPLを自動継承せず、各manifest.jsonの確認が必要。"
repo: "wssfk12138/android-english-multiple-choice-practice-machine"
stars: 202
forks: 21
open_issues: 0
size_kb: 17976
language: "TypeScript"
created: "2026-08-08"
updated: "2026-12-03"
archived: false
license: "GPL-3.0"
commits_30d: 1
commits_90d: 16
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2123390607766991045"]
fetched_at: "2026-12-25T02:26:40.999008+00:00"
---

# 英语刷题机 Android

## 出来ること

- 作者の説明では、考研英語（一）（二）の内蔵題庫をオフラインで演習できる。完形填空、読解、Part B、選詞填空、段落マッチング、リスニングに対応し、篇目のランダム出題や選択肢の並べ替えが可能。誤答ノート、単語帳、途中再開、AIによる翻訳・誤答への助言・題庫校正を備える。ESQ 1.0/1.1、DOC、DOCX、文字層のあるPDF、音声ファイルを取り込める。Windows版との同一LAN内の学習記録同期は任意設定。

## 目的・背景

- 英語の客観式試験を反復練習するためのアプリ。題庫と学習記録を端末に保存し、AIを有効にしなくても基礎演習と採点を利用できる。AI接続先は利用者が設定する。題庫のAI校正では構造化された下書きを利用者が項目ごとに確認してから登録する。

## 依存関係

- READMEのソースビルド環境はNode.js 22.13以上、Corepack/pnpm 11、JDK 21、Android Studio、Android SDK Platform 36。AI利用時は対応するAPIサービスとモデルの設定が必要。OpenAI互換プロトコルを使うOllama、LM Studioなども接続先の候補として記載されている。

## 実行条件

- Android 8.0以上のスマートフォン・タブレット向け。READMEは1.0.1のAPKを案内している。Windows版は独立したリポジトリでWindows 10/11向けに配布。同期には同一LAN上のWindows側ホストを利用者が有効化し、生成した口令でAndroid側をペアリングする必要がある。APIキーはAndroid Keystore/AES-GCMで保存すると作者は説明している。スキャン画像のみのPDFなどは手動OCR・整理が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにあるAndroid向け手順は、1.0.1のReleaseからAPKを取得して端末でインストールし、内蔵題庫で演習を開始する流れ。AIを使う場合は設定でBase URL、API Key、既定モデルなどを指定する。ソースからビルドする場合はfrontendで`corepack.cmd pnpm install`、`corepack.cmd pnpm run build`、`corepack.cmd pnpm exec cap sync android`を実行し、androidディレクトリで`.\gradlew.bat assembleDebug`を実行する。Debug APKの出力先は`frontend/android/app/build/outputs/apk/debug/app-debug.apk`。

## 変更履歴

- 2026-12-25: 初回登録

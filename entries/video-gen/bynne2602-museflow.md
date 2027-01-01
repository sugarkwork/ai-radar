---
name: "26Flow"
genre: "video-gen"
url: "https://github.com/bynne2602/museflow"
repo: "bynne2602/museflow"
stars: 175
forks: 94
open_issues: 1
size_kb: 44790
language: "JavaScript"
created: "2026-10-09"
updated: "2026-10-12"
archived: false
license: "GPL-2.0"
commits_30d: 0
commits_90d: 39
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137972417045909538"]
fetched_at: "2027-01-01T00:11:08.207619+00:00"
---

# 26Flow

## 出来ること

- Muse.aiのサインイン済みセッションを使い、ノードを接続して画像・動画生成ワークフローを作成できます。生成した動画クリップをタイムラインで並べ、プレビューし、WebMまたはMP4で書き出せます。ワークフローはJSONとして保存・読み込みでき、ブラウザー拡張機能のストレージにも保存されます。

## 目的・背景

- ノードキャンバスで生成処理を組み立て、スクリプトから画像・動画ノードとタイムラインを作成できる、Muse.ai向けのビジュアルワークフロー拡張機能です。

## 依存関係

- Chromium系ブラウザーのManifest V3拡張機能に対応した環境、アクティブなMuse.aiサインイン済みセッションが必要です。生成中はMuse.aiのチャットページを開いておきます。独立した生成バックエンドやAPIキー、Docker、npmのビルド手順は不要とREADMEに記載されています。MP4書き出しには拡張機能に同梱されたFFmpeg WebAssemblyエンジンを使います。

## 実行条件

- Muse.aiのアカウントおよびページ機能により、アスペクト比、音声、動画の利用可否が変わります。プロンプトと選択した参照画像は生成実行時にMuse.aiへ送信されます。MP4処理は端末上で行われるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. MuseFlow-extension.zipをダウンロードして展開します。
2. ブラウザーの拡張機能ページで開発者モードを有効にし、「Load unpacked」でmanifest.jsonを含むフォルダーを選びます。
3. Muse.aiにサインインしてチャットページを開き、26Flowでセッション状態を確認します。
4. PromptノードとGenerate ImageまたはGenerate Videoノードを追加し、出力を生成ノードの入力につなぎます。
5. 設定して生成を実行します。動画はTimelineに追加して順序や長さを調整し、プレビューまたは書き出しを行います。

## 変更履歴

- 2027-01-01: 初回登録

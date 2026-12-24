---
name: "Clypra"
genre: "other"
url: "https://github.com/AIEraDev/Clypra"
repo: "AIEraDev/Clypra"
license: "MIT"
stars: 3419
language: "TypeScript"
created: "2026-04-26"
updated: "2026-12-23"
forks: 355
open_issues: 26
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 57405
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿の「クラウドに依存しない」という説明に対し、READMEは性能テレメトリを収集し、Clypra Studio Admin Consoleで分析すると記載しています。編集処理がローカルであることとは区別が必要で、テレメトリ送信の具体的条件はREADMEから確認できません。 投稿の「クラウドに依存しない」という説明は、編集処理がローカルで行われるという意味ではREADMEと整合しますが、READMEには性能テレメトリを収集し管理コンソールで分析するとあります。送信の具体的な条件はREADMEの記載範囲では確認できません。また、投稿にある自動保存はREADMEで確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2133831380027207868"]
fetched_at: "2026-12-24T06:13:28.070894+00:00"
---

# Clypra

## 出来ること

- 公式READMEによると、マルチトラックのタイムライン編集、フレーム単位のトリミング、Undo/Redo、リアルタイムのピーク・RMS波形表示、テキスト装飾やオーバーレイ、フィルター、プレビューに対応。MP4、MOV、WebM、MKV、MP3、WAV、PNGの読み込みと、ProRes/H.264書き出しを記載しています。性能テレメトリについては、デコード時間などの数値、OS、GPU情報を収集し、管理コンソールで分析すると説明されています。

## 目的・背景

- 無料・オープンソースのデスクトップ動画編集ソフトとしてREADMEで紹介されています。投稿はローカル編集とクラウド非依存を説明していますが、READMEには性能テレメトリの収集・分析も記載されています。

## 依存関係

- README記載の構成は、Rust/Tauri v2のネイティブ側、React 19のフロントエンド、FFmpegです。開発時の前提条件としてNode.js 22、npm、rustup経由のRust stable、TauriとネイティブFFmpegサイドカー用のプラットフォームビルドツールを挙げています。

## 実行条件

- READMEはmacOS（Apple Silicon・Intel）、Windows 10/11、Linux（x86_64・ARM64）向けのデスクトップ版を記載しています。既成バイナリはGitHub Releasesから入手でき、開発実行にはNode.js 22、npm、Rust stable等が必要です。ネイティブメディアサイドカーがない場合は `npm run setup:sidecars` を先に実行する手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発実行はREADMEの手順に従い、リポジトリをcloneして `npm ci`、`.env.example` から `.env` を作成し、`npm run tauri dev` を実行します。ネイティブメディアサイドカーが利用できない場合は、先に `npm run setup:sidecars` を実行します。

## 変更履歴

- 2026-12-24: 初回登録

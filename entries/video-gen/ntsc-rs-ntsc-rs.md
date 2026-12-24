---
name: "ntsc-rs"
genre: "video-gen"
url: "https://github.com/ntsc-rs/ntsc-rs"
repo: "ntsc-rs/ntsc-rs"
license: "unknown"
language: "Rust"
created: "2023-08-24"
updated: "2026-12-24"
forks: 81
open_issues: 60
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 21
size_kb: 27885
archived: false
flags: ["unverified"]
risk_notes: "READMEではLinuxでの実行に必要なGStreamerパッケージがあるとされていますが、具体的な一覧はREADME内のインストール文書へのリンク先にあります。ライセンスは取得情報でunknownです。 GitHub APIでライセンスを確認できていません。"
stars: 2809
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cryptowluha/status/2136067669941960841"]
fetched_at: "2026-12-24T18:05:39.490669+00:00"
---

# ntsc-rs

## 出来ること

- NTSCおよびVHSの映像アーティファクトを再現する動画エフェクトです。After Effects、Premiere、OpenFXのプラグイン、または単体アプリケーションとして利用できます。

## 目的・背景

- READMEによると、ntsc-rsはntscqtを元にしたRust移植です。マルチスレッド化したRustで画像処理を再実装し、おおむねリアルタイムの速度で動作することを目指しています。元実装と完全に同一ではなく、処理パスの見た目が異なる箇所や追加された処理パスがあります。

## 依存関係

- Linuxでは、READMEが案内するGStreamerパッケージをインストールしないと正常に動作しないとされています。必要なパッケージの具体名はREADME本文ではなく、リンク先のインストール文書に記載されています。

## 実行条件

- After Effects、Premiere、OpenFXプラグイン、単体アプリケーションとして利用可能です。ダウンロードは公式リリースページから行うよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リリースページから最新版を取得し、READMEからリンクされている実行・インストール文書に従って起動します。Linuxでは同文書に記載されたGStreamerパッケージも必要です。

## 変更履歴

- 2026-12-24: 初回登録

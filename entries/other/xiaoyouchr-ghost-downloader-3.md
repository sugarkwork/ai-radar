---
name: "Ghost Downloader 3"
genre: "other"
url: "https://github.com/XiaoYouChR/Ghost-Downloader-3"
flags: ["unverified"]
risk_notes: "投稿にあるクリップボード監視・ダウンロードキューは、確認したREADMEでは記載を確認できなかった。READMEの記載がないことは非対応を意味しない。高速化やアンチボット検知に関する説明はプロジェクト側の主張で、独立検証は未確認。"
repo: "XiaoYouChR/Ghost-Downloader-3"
stars: 25349
forks: 1668
open_issues: 116
size_kb: 115076
language: "Python"
created: "2023-08-16"
updated: "2026-12-08"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/bkdgiffug/status/2121205434098778151"]
fetched_at: "2026-12-10T23:42:03.777492+00:00"
---

# Ghost Downloader 3

## 出来ること

- 公式READMEはHTTP、Magnet/BT、FTP、M3U8、MPEG-DASH、eD2k、YouTube、Bilibili、GitHub、HuggingFaceからのダウンロード機能を列挙し、ダウンロード中のURL・ヘッダー・プロキシ変更と進捗保持を説明している。READMEでは「aria2」互換RPC APIにも言及。これらはREADMEの説明であり、独立した性能・動作検証ではない。投稿者は多スレッド、レジューム、キュー、クリップボード監視、プロキシ設定も紹介しているが、確認したREADMEではキューとクリップボード監視の記載を確認できなかった。

## 目的・背景

- READMEによると、Bilibiliのクリエイターが素材を管理するための個人プロジェクトとして始まり、現在は複数のプラットフォームに対応している。

## 依存関係

- READMEで確認できる実行時の注意点は、Qt 6.6以降はAVX命令セットのないCPUをサポートしないこと。その他の依存関係は、確認したREADMEの範囲では不明。

## 実行条件

- README記載の対応条件は、Windows 10以降（x86_64/arm64）、macOS 13.0以降（x86_64/arm64）、Linux glibc 2.35以降（x86_64/arm64）、Android 9.0以降（arm64-v8a）。Qt 6.6以降ではAVX対応CPUが必要。

対応言語: READMEの表示言語は英語と簡体字中国語。アプリの利用者向け自然言語の対応範囲は、READMEに掲載されたCrowdin翻訳の説明だけでは全対応言語を確定できない。（出典: https://github.com/XiaoYouChR/Ghost-Downloader-3）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCLI手順: アプリの Settings → Command Line Tool から `ghd` をインストールし、`ghd probe <url>` でURLをプレビュー、`ghd add <url>` でタスクを追加して開始する。これはREADMEに記載された手順であり、ここでは実機での再現を確認していない。

## 変更履歴

- 2026-12-10: 初回登録

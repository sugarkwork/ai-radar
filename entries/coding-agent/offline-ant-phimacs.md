---
name: "Phimacs"
genre: "coding-agent"
url: "https://github.com/offline-ant/phimacs"
flags: ["unverified"]
risk_notes: "READMEではLinuxのみ、Pi 1.5.2でテスト済みと説明されています。また、READMEの手順はmainブランチ向けで、v0.1.0リリースには掲載機能の一部がないと記載されています。実機での動作は独立確認していません。"
repo: "offline-ant/phimacs"
stars: 10
forks: 4
open_issues: 0
size_kb: 8451
language: "Emacs Lisp"
created: "2026-11-17"
updated: "2026-11-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 37
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123672739886100489"]
fetched_at: "2026-12-25T16:35:54.620116+00:00"
---

# Phimacs

## 出来ること

- Emacs上でPiコーディングエージェントを扱うための構成です。エージェントの継続実行、プロジェクトごとの作業スペース、workerへのタスク委任、共有ターミナルなどを追加します。任意機能としてブラウザー操作、音声入力・読み上げ等のパッケージも案内されています。

## 目的・背景

- 作者がHerdrの端末ワークスペースで使っていた機能をEmacsパッケージとして組み直したものです。READMEでは、作者自身の用途をもとに作成した初期段階のプロジェクトで、他の用途向けの保守を予定していないと説明しています。

## 依存関係

- 完全なEmacs構成ではGit、Cコンパイラ、Node.js 24以降、tree-sitterとmodule supportを有効にしてビルドしたEmacs 31.1以降が必要です。Piが未導入の場合は、README記載のPi 1.5.2をnpmで導入する手順があります。

## 実行条件

- README記載の対応OSはLinuxのみです。Pi 1.5.2でテスト済みとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの完全構成手順では、必要なLinux依存環境を用意し、必要ならPi 1.5.2を導入してから、リポジトリをcloneし、`npm ci --ignore-scripts`、`npm run compile`を実行します。続いてPiで`/login`と`/model`を設定し、`phimacs setup`を一度実行した後、プロジェクトディレクトリで`phimacs`を起動します。手順はmainブランチ向けです。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "流氓软件克星（RogueCleaner）"
genre: "other"
url: "https://github.com/aakk007/RogueCleaner"
repo: "aakk007/RogueCleaner"
license: "MIT"
stars: 1329
language: "C#"
created: "2026-07-20"
updated: "2026-08-13"
forks: 75
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 473
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/bkdgiffug/status/2121503900792483960"]
fetched_at: "2026-12-14T01:46:01.757113+00:00"
---

# 流氓软件克星（RogueCleaner）

## 出来ること

- READMEによると、右クリックメニュー、スタートアップ、サービス、タスクスケジューラ、ブラウザー拡張、ファイル関連付けなどをスキャンして管理するWindows向けツール。スキャン結果の表示、レポート出力、清理前のバックアップ、復元センターからのロールバックについても説明されています。これらはREADMEに記載された機能であり、独立した動作確認の結果ではありません。

## 目的・背景

- READMEでは、ソフトウェアが右クリックメニューやスタートアップ、ブラウザー拡張、バックグラウンドサービスなどに残す項目を見つけ、管理する目的が説明されています。誤認や誤操作を避けるため、主プログラムと付属コンポーネントを区別し、既定では清理せず、結果を未選択にする方針も記載されています。

## 依存関係

- READMEによると、v2はC# WinFormsの単一exe構成で、実行時にPowerShellスクリプトや外部ルールファイルを必要としません。ビルドにはWindows付属の.NET Framework 4.xコンパイラーが必要とされています。

## 実行条件

- READMEの利用手順は、GitHub Releaseから「流氓软件克星.exe」をダウンロードしてダブルクリックする方法です。初回実行時にexeと同じフォルダーへ「流氓软件克星数据」ディレクトリーを作成すると説明されています。通常権限で起動し、システム項目の処理時に必要に応じてWindows UACを要求する仕様との記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEが案内するGitHub Releaseから直出しEXEを入手する。
2. EXEをダブルクリックして起動する。
3. スキャン結果を確認し、必要な項目を選んで処理する。READMEでは、既定で項目は選択されず、処理前に確認し、処理前バックアップと復元センターを提供すると説明されています。

README記載の手順・機能を整理したもので、実機での動作確認は行っていません。

## 変更履歴

- 2026-12-14: 初回登録

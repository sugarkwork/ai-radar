---
name: "tchMaterial-parser"
genre: "other"
url: "https://github.com/happycola233/tchMaterial-parser"
repo: "happycola233/tchMaterial-parser"
license: "MIT"
stars: 7884
language: "Python"
created: "2023-08-10"
updated: "2026-10-16"
forks: 1008
open_issues: 11
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 22
size_kb: 30146
archived: false
flags: ["unverified"]
risk_notes: "Access Tokenなしでの取得方法は長期有効ではないとREADMEに記載。Tokenの取得にはプラットフォームへのログインが必要で、Tokenには有効期限がある。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119643894568964261"]
fetched_at: "2026-11-23T01:37:07.020665+00:00"
---

# tchMaterial-parser

> 出典の確認日時: 2026-11-23 01:36 UTC ～ 2026-11-23 01:37 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 国家中小学智慧教育平台の電子教科書プレビューURLを解析し、複数の教科書ファイルを一括ダウンロードする。ファイル名の自動設定、ダウンロード済みファイルのスキップ、PDFへのしおり追加、進捗・エラーの確認、停止や再試行に対応するとREADMEに記載されている。

## 目的・背景

- プラットフォームから電子教科書を取得する作業を簡単にするためのツール。READMEによると、教材の保管・ホスティング・配布は行わず、リソースはプラットフォームから直接取得する。利用者はプラットフォームの利用規約と地域の法令に従う必要がある。

## 依存関係

- READMEには実行時の依存パッケージ一覧の記載がない。

## 実行条件

- READMEでは、ソースから実行する場合はPython 3.10以降と記載。GUIが必要で、Windows、Linux、macOSに対応するとしている。配布版はWindows 10（Server 2019）以降、Linux、macOS 10.15以降のx86_64およびArm64向けと説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから利用環境に合う配布版を入手して起動し、電子教科書のプレビューURLを入力してダウンロードする。複数URLは1行ずつ入力できる。READMEではAccess Tokenの設定は任意だが、Tokenなしの取得方法は長期有効ではないためTokenの設定を推奨している。Token取得手順はログイン後にブラウザーの開発者コンソールを使う方法として記載されている。

## 変更履歴

- 2026-12-05: 初回登録

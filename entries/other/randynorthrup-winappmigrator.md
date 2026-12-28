---
name: "WinAppMigrator"
genre: "other"
url: "https://github.com/RandyNorthrup/WinAppMigrator"
repo: "RandyNorthrup/WinAppMigrator"
license: "MIT"
stars: 156
language: "Rust"
created: "2026-06-12"
updated: "2026-12-27"
forks: 15
open_issues: 1
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 15930
archived: false
flags: ["unverified"]
risk_notes: "READMEは移行機能や対応条件を説明していますが、個々のアプリの移行成功や、投稿にある「一部アプリは再認証が必要」という条件は独立に確認できていません。READMEにも、移行先PCで実行できないアプリは処理前に拒否するとあります。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2137366171209138411"]
fetched_at: "2026-12-28T17:43:31.164741+00:00"
---

# WinAppMigrator

## 出来ること

- 公式READMEによると、Windowsにインストール済みのアプリを別PCで実行するためのインストーラーとしてまとめられます。ローカルPC、接続した旧PCのドライブ、VHD/VHDXイメージ、ネットワーク上のPCからアプリを選べます。パッケージが大きい場合はEXEとデータファイルの2ファイルになります。

## 目的・背景

- 元のインストーラーが見つからない場合や旧PCが起動しない場合に、既存のインストール状態から移行用インストーラーを作る用途です。READMEは、ファイル・レジストリ項目・サービス・ランタイムなどを収集対象として説明しています。

## 依存関係

- READMEに記載された利用方法では、Windows 10または11上でWinAppMigratorを実行し、管理者承認が必要です。ネットワーク経由で旧PCを読む場合は、旧PC側でWinAppMigrator Clientを実行します。

## 実行条件

- READMEでは本体の実行環境をWindows 10/11、x64プログラムと説明しています。Windows on Armではエミュレーションで実行するとあります。移行元はWindows 7、Vista、8、8.1を含み、READMEにはWindows 7/8/10のPCをネットワーク経由で扱う手順もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: リリースからWinAppMigratorをダウンロードして実行し、This PC、Connected Drive、Disk Image、またはNetwork PCを選択します。移行するアプリを選び、必要に応じてライセンスデータやユーザーデータを含め、インストーラーを作成します。旧PCが起動する場合はClientを旧PCで実行し、表示されたコードを本体に入力して接続します。

## 変更履歴

- 2026-12-28: 初回登録

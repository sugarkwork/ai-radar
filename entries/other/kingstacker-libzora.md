---
name: "Libzora"
genre: "other"
url: "https://github.com/kingstacker/Libzora"
repo: "kingstacker/Libzora"
license: "GPL-3.0"
stars: 157
language: "C#"
created: "2026-08-05"
updated: "2027-01-02"
forks: 9
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 111828
archived: false
flags: ["unverified"]
risk_notes: "READMEは開発ブランチの機能一覧と明記しており、インストール済み版の機能はリリースノートで確認するよう案内しています。投稿のLinux「テスト中」とREADMEのLinux向け配布案内は一致しません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/fhwofjow51260/status/2129920736550846866"]
fetched_at: "2027-01-02T10:21:29.502504+00:00"
---

# Libzora

## 出来ること

- 電子書籍の取り込み・整理、読書と注釈、KindleとのUSB双方向同期に対応するとREADMEに記載されています。AIアシスタントでは本について質問する、章の要約や本の概要を得る、選択箇所を説明する機能が案内されています。デスクトップではDeepSeek、OpenAIまたは互換プロバイダーへの接続設定、モデル一覧取得、接続テストができます。

## 目的・背景

- ローカルの電子書籍ライブラリ管理、読書、注釈、Kindleとの同期をまとめるオープンソースの電子書籍リーダー兼Kindle管理ツールです。

## 依存関係

- ローカル読書にCalibreは不要です。一部形式の変換には、設定から任意のコンバーターを取得するか、既存の`ebook-convert`実行ファイルを指定します。KFX Inputは同梱され、ローカルでインストールできます。

## 実行条件

- README記載のデスクトップ要件はWindows 11 x64、macOS 12以降、LinuxはDebian/Ubuntu向け`.deb`またはその他ディストリビューション向け`.tar.gz`です。iPhone/iPad版はTestFlightベータ、Android版は公開配布なしとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ版をダウンロードページまたはGitHub Releasesから選んでインストールします。電子書籍を取り込み、Kindle同期は端末をUSBデータケーブルで接続してロック解除し、書籍スキャン完了後に端末ページの同期操作を選びます。同期前に差分を確認して確定します。AIアシスタントはデスクトップ設定でプロバイダーとモデルを選び、接続をテストして利用します。オンラインAI要求では質問、関連する会話履歴、書籍抜粋、添付画像が選択したプロバイダーへ送信されます。

## 変更履歴

- 2027-01-02: 初回登録

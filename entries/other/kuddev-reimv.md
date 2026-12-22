---
name: "ReimV"
genre: "other"
url: "https://github.com/Kuddev/reimv"
flags: ["unverified"]
risk_notes: "READMEでは、この署名なしプレビューは準備済みの認可済みVMと互換性のあるFastQVMビルドが必要とされ、一部コンポーネントのダウンロードはHTTP 404で、新規デバイス作成は未対応です。Windowsでの実用性や再現性は独立に確認していません。"
repo: "Kuddev/reimv"
stars: 41
forks: 11
open_issues: 0
size_kb: 25088
language: "Go"
created: "2026-12-04"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135163865545798040"]
fetched_at: "2026-12-22T03:56:56.105254+00:00"
---

# ReimV

## 出来ること

- 公式READMEによると、既存のiOSデバイスをライブラリから起動して独立ウィンドウで操作できます。IPAの検査・アップロード・インストール・起動やクラッシュログ取得、stdio MCPサーバー経由のUI操作機能も記載されています。これらはREADMEに記された機能であり、独立した動作確認ではありません。

## 目的・背景

- READMEは、既に用意された認可済みVMをWindows x64で起動するためのネイティブランチャーとして説明しています。ランチャーにFastQVMエンジンやOSイメージは含まれず、Appleのソフトウェアは利用者が適用されるライセンスに従って用意する必要があります。

## 依存関係

- README記載の起動には、互換性のあるFastQVMビルドと、事前に準備されたVMが必要です。FastQVMエンジンはランチャーに同梱されません。

## 実行条件

- READMEが案内する配布物はWindows x64 previewです。署名なしのプレビュー版で、一部コンポーネントの取得がHTTP 404となる場合があり、現行リリースでは新規デバイス作成に対応していないと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuickstartに従い、ReimVランチャーを展開して書き込み可能なディレクトリに置き、ネイティブFastQVMエンジン（fastqvm.exe、そのDLLとmanifest）をengineサブディレクトリに配置します。その後、ライブラリから既存デバイスを起動します。READMEは準備済みVMと互換エンジンが前提であるとしています。

## 変更履歴

- 2026-12-22: 初回登録

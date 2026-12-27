---
name: "ExifCleaner"
genre: "other"
url: "https://github.com/szTheory/exifcleaner"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は写真・動画・PDFなどのメタデータが処理後に消えると広く説明していますが、READMEはPDFのメタデータが復元可能で安全な消去を保証できないと明記しています。また、RAFは対応形式一覧に含まれる一方、安全な処理を保証できず書き込み前に拒否されます。 PDFはメタデータの更新を元に戻せるため安全な消去を保証できません。TIFFは一部が残る可能性があり、AVIFにも部分的な削除の報告が調査中です。RAFは安全な処理を保証できず、書き込み前に拒否されます。アプリはコード署名されていません。"
repo: "szTheory/exifcleaner"
stars: 2986
forks: 182
open_issues: 41
size_kb: 27886
language: "TypeScript"
created: "2019-12-05"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124657430319776078"]
fetched_at: "2026-12-27T06:21:17.946949+00:00"
---

# ExifCleaner

## 出来ること

- ファイルやフォルダーをドラッグ＆ドロップして、対応ファイルのメタデータを処理できます。フォルダー内のファイルを再帰的に処理し、処理前後の差分を確認できます。向きやタイムスタンプの保持、コピーとして保存、macOS拡張属性の削除にも対応するとREADMEにあります。

## 目的・背景

- 写真などのファイルに含まれるメタデータを削除するデスクトップアプリです。削除の完全性は形式ごとに異なり、PDFでは可逆的な更新となるなど、READMEに明記された制限があります。

## 依存関係

- ExifToolに依存し、READMEではstay-open protocolを使ったバッチ処理と、ExifToolの書き込み制限を説明しています。

## 実行条件

- 64-bitのmacOS 13以降、Windows 10以降、Linuxに対応するとREADMEに記載されています。macOSはApple SiliconとIntel向けの別ビルドがあります。LinuxのAppImageは実行可能にする必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式GitHub ReleasesからOSに合うビルドを入手し、アプリにファイルまたはフォルダーをドラッグ＆ドロップします。必要に応じて処理後のファイルを展開し、メタデータの処理前後の差分を確認します。

## 変更履歴

- 2026-12-27: 初回登録

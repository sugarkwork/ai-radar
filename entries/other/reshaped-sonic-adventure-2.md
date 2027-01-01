---
name: "Sonic Adventure 2 decompilation and Dreamcast GCC port"
genre: "other"
url: "https://github.com/reshaped/sonic-adventure-2"
repo: "reshaped/sonic-adventure-2"
license: "unknown"
stars: 104
language: "C"
created: "2026-11-25"
updated: "2026-12-28"
forks: 17
open_issues: 2
commits_30d: 24
commit_cadence: "daily"
commits_90d: 27
size_kb: 15559
archived: false
flags: ["unverified"]
risk_notes: "The repository does not include disc files; a user's own disc or complete extraction is required for full builds. README states tools and engine are MIT, but the supplied README excerpt cuts off the license details, so the complete license scope and game asset rights are not established here. The source post's claim about a contributor's Dreamcast launch-title work is not verified by the supplied README. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2126273579582980135"]
fetched_at: "2027-01-01T11:29:16.011067+00:00"
---

# Sonic Adventure 2 decompilation and Dreamcast GCC port

## 出来ること

- READMEは、日本・米国・欧州版のDreamcast版『Sonic Adventure 2』（v1.008）について、全68バイナリのコードがソースから再ビルドされ、バイト単位で一致すると説明しています。GCC 16.2とSH4ZAMを使うDreamcast向けポートもあり、16:9表示、60 fps設定などの追加機能が記載されています。

## 目的・背景

- 逆コンパイルされたソースを対応するゲームのバイナリと照合できる形で提供し、同じソースからDreamcast向けGCCポートもビルドできるようにするプロジェクトです。READMEは、バイト一致が出力の一致を示す一方、元のソーステキストやビルド設定そのものを証明するわけではないと説明しています。

## 依存関係

- 通常のmatching buildはx86-64 Linux、GNU make 4.3以降、Python 3.8以降、Cコンパイラ、sha256sum、timeoutが必要です。初回はwiboとSHCの5リリースを取得するためcurl、tar、gzipも必要です。GCCポートはx86-64 LinuxまたはmacOSで、GCC 16.2、SH4ZAM、C++コンパイラが必要とされています。

## 実行条件

- 完全なビルドには対象ディスクの.gdiとトラック、または抽出済みファイルが必要です。READMEはディスクファイルをリポジトリに含めないと記載しています。ディスクなしのmake checkはリンク済みソースをハッシュで確認しますが、完全なバイナリは再ビルドしません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ディスクの.gdiとトラックをorig/に置くか、GDI=/path/to/disc.gdiを指定してmakeを実行します。米国版・欧州版では各ビルドコマンドにREGION=usまたはREGION=euを付けます。ディスクなしでソース確認を行う場合はmake check、GCCポートのGDIを作る場合はmake dc-discを使います。macOSではGNU makeを導入し、gmake dc-discを実行します。

## 変更履歴

- 2027-01-01: 初回登録

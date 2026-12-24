---
name: "Sticky × XIAO Robot Kit"
genre: "other"
url: "https://github.com/AYproject/XIAO-Robot-Kit-Sticky"
repo: "AYproject/XIAO-Robot-Kit-Sticky"
license: "Apache-2.0"
stars: 1
language: "C"
created: "2026-12-10"
updated: "2026-12-10"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 4318
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/ahm3dhub/status/2133681140363821132"]
fetched_at: "2026-12-24T23:44:55.225876+00:00"
---

# Sticky × XIAO Robot Kit

## 出来ること

- reTerminal StickyからXIAO Robot KitのローバーをBLEで操作できます。コントローラーにはタッチ操縦、プリセットアクション、オフライン中国語音声コマンドの3モードがあり、別のStickyをローバーの表情表示用ヘッドとして使えます。READMEでは、ヘッド側の6軸IMUによる動作連動表情や、画面タッチによる表情操作も説明されています。

## 目的・背景

- コントローラー、ローバー、表情表示用ヘッドの3機器を連携させ、制御・表情表示・音声認識を各機器上で実行する構成です。READMEはクラウドなしで動作すると説明しています。

## 依存関係

- README記載のビルド環境は、Sticky用がESP-IDF v5.4.4、ESP32-S3、32 MB Flash、8 MB PSRAM、Robot Kit用がESP-IDF v6.0.2、ESP32-S3 Plus、16 MB Flash、8 MB PSRAMです。プリビルド書き込み手順ではPythonとesptool 5.xを使用します。

## 実行条件

- READMEの手順はWindowsのCOMポート例を使用しています。プロジェクトパスに空白または非ASCII文字がある場合は、ファームウェアディレクトリ、shared_protocol、toolsをASCIIのみのパスへコピーしてからビルドするよう記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応するESP-IDFを有効にし、Windowsでは必要に応じて各プロジェクトを空白のないASCIIパスへコピーします。README記載例では `tools/build.ps1 -Firmware Robot` または `tools/build.ps1 -Firmware Sticky` でビルドできます。書き込みはローバーに `idf.py -p COM36 app-flash`、Stickyに `idf.py -p COM37 flash` または条件に応じて `app-flash` を使います。書き込み方式を選ぶ前に、ローバー上のファームウェアとパーティション構成を確認してください。

## 変更履歴

- 2026-12-24: 初回登録

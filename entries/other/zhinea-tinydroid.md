---
name: "Tinydroid"
genre: "other"
url: "https://github.com/zhinea/tinydroid"
repo: "zhinea/tinydroid"
license: "unknown"
stars: 812
language: "C"
created: "2026-12-28"
updated: "2026-12-29"
forks: 108
open_issues: 15
commits_30d: 53
commit_cadence: "daily"
commits_90d: 53
size_kb: 6920
archived: false
flags: ["unverified"]
risk_notes: "README記載のメモリ・ディスク使用量やアプリ互換性の数値は作者の説明で、独立した実測としては確認していません。READMEは個人・非商用利用向けとし、業務利用には有料ライセンスが必要と記載しています。リポジトリの測定ライセンス表示はunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/aiaicreate/status/2137555446462591211"]
fetched_at: "2026-12-29T04:14:11.918769+00:00"
---

# Tinydroid

## 出来ること

- Tinydroidは、PC上でAndroidアプリを実行する実験的な互換レイヤーです。作者はWindows、Linux、ブラウザーで動作し、APKをウィンドウへドラッグして起動できると説明しています。Android Studioのエミュレーターとは異なり、Android全体を仮想マシンで起動しない設計としています。READMEによると、Android標準ビュー、Jetpack Compose、Flutter、React Native、アプリ内Webページ、C/C++を使うアプリなどを対象にし、カメラ、Bluetooth、Google Play、32-bitライブラリなどには未対応です。

## 目的・背景

- Androidアプリの試用と開発を目的に、Android端末全体を起動せずアプリを動かす互換レイヤーとして説明されています。READMEはボット利用、大量アカウント作成、不正行為を禁止し、1台のPCにつき1つのTinydroidに制限するとしています。

## 依存関係

- READMEには、アプリのARM64ライブラリを実行時にx86-64へ変換すること、AOSP 11のフレームワークをDEX用仮想マシン上で動かすこと、ブラウザー版がWebAssemblyであることが記載されています。個別のビルド依存関係はREADME本文では確認できません。

## 実行条件

- README記載のWindows版は64-bit Windows 10 1803以降、Linux版はx86-64が対象です。Windowsは配布ZIPを展開して実行ファイルを起動、Linuxは配布アーカイブを展開後 `./tinydroid --serve 8080 --net` を実行します。ブラウザー版はWebAssemblyで、JITなしのため遅いと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsはGitHub ReleasesからZIPを取得して展開し、`tinydroid-v<version>.exe` を起動してAPKをウィンドウへドラッグします。Linuxは配布アーカイブを展開して `./tinydroid --serve 8080 --net` を実行します。開発用途では `adb connect localhost:5555`、`adb install app-debug.apk`、`adb logcat` を使う手順がREADMEにあります。

## 変更履歴

- 2026-12-29: 初回登録

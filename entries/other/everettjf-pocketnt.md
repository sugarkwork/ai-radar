---
name: "PocketNT"
genre: "other"
url: "https://github.com/everettjf/PocketNT"
repo: "everettjf/PocketNT"
license: "GPL-3.0"
stars: 923
language: "C++"
created: "2026-12-26"
updated: "2026-12-27"
forks: 60
open_issues: 100
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3358
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、動作確認はPixel 10 Pro 1台のみで、多くのプログラムはまだ起動しない可能性があります。Windowsのファイル権限などの境界をPocketNT内部では強制せず、ブラウザーのサンドボックスもWindows上より保護が弱いと説明されています。信頼できないファイルは開かないようREADMEが案内しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2137130115976872180"]
fetched_at: "2026-12-27T11:24:23.016823+00:00"
---

# PocketNT

## 出来ること

- Android上でWindowsの64ビットプログラムを動かすユーザーモードNTカーネルです。ARM64プログラムは端末のCPU上で直接実行し、x64プログラムはWindows 11 for ArmのPrismを介して実行するとREADMEは説明しています。対応例としてFirefox、Visual Studio Code、LibreOffice、VLCなどを挙げています。x86の32ビットプログラムは非対応です。

## 目的・背景

- WindowsプログラムをAndroid端末上で動かすことを目的としたプロジェクトです。READMEによると、仮想マシンを使わず、WindowsプログラムとMicrosoft製DLLを通常のAndroidプロセス内で動かし、PocketNTがシステムコールを処理します。

## 依存関係

- arm64対応のAndroid端末が必要です。Windows 11のイメージはアプリに同梱されず、Microsoftのサーバーからダウンロードされます。

## 実行条件

- Android 12以降、空き容量約13 GB、Windows 11のライセンスが必要です。README記載の動作確認環境はPixel 10 Pro、Windows 11 Pro 26H2（build 26300.10251）です。アプリの対応言語は英語と簡体字中国語、Windowsの選択言語も英語または簡体字中国語です。

対応言語: アプリの表示言語は英語と簡体字中国語。Windowsのセットアップ時に選べる言語も英語と簡体字中国語。README記載の試験環境もこの2言語。（出典: https://github.com/everettjf/PocketNT）
日本語対応: READMEで明記されたアプリ言語とWindowsセットアップ言語は英語・簡体字中国語です。日本語対応の記載は確認できません。（出典: https://github.com/everettjf/PocketNT）

## 最短手順

- 1. GitHub ReleasesからAPKを取得して端末にインストールします。2. Windowsの言語を英語または簡体字中国語から選び、Microsoftの規約に同意します。3.「Download and install」をタップします。Windowsイメージ約6.4 GBをMicrosoftのサーバーからダウンロードし、検証してインストールするとREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録

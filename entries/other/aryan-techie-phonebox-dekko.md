---
name: "Dekko"
genre: "other"
url: "https://github.com/Aryan-Techie/phonebox-dekko"
flags: ["unverified"]
risk_notes: "READMEによるとLinuxのi3・niriでは作者による動作確認が未実施。GNOME・KDE等では起動中アプリの判別ができない。画面録画にはmacOS 15以降が必要。"
repo: "Aryan-Techie/phonebox-dekko"
stars: 112
forks: 5
open_issues: 0
size_kb: 51855
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 98
commits_90d: 98
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2136289326158008619"]
fetched_at: "2026-12-25T06:09:21.536283+00:00"
---

# Dekko

## 出来ること

- Android、iPhone、iPadをMac・Linuxのタッチパネルとして使用できる。アプリやWebサイトの起動、音量・音声出力の操作、システム状態表示、スクリーンショット、画面録画、タスク管理、音楽操作に対応するとREADMEは説明している。PCのロック時には時計、天気、予定などを表示するStandby画面に切り替わる。

## 目的・背景

- 使わなくなった端末をキーボード横の操作パネルとして再利用する。PhoneBoxが端末とPCの接続を担当し、Dekkoが画面、PC側の補助プログラム、インストーラーを提供する。

## 依存関係

- PhoneBoxが必要。MacではAppleのコマンドラインツールを使用し、音楽機能にはnowplaying-cliを案内している。Linuxではsystemd、Python 3.9以降、pactlが必要で、音楽機能にはplayerctlを案内している。WebサイトのショートカットにはMacでSafariまたはChromium系、LinuxでChromium系ブラウザーを使用する。

## 実行条件

- MacはmacOS 14以降。Linuxはsystemd環境。対応端末は2014年以降のAndroid、iPhone 6s、iPad Air 2以降と記載されている。AndroidはPhoneBoxアプリを使いUSBまたはWi-Fiで接続する。iPhone・iPadはWi-Fi経由でSafariを使用する。Linuxのデスクトップ機能には環境ごとの制限がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. PhoneBoxの公式GitHub ReleasesからPC版を導入し、Androidの場合は端末版も導入して接続する。2. Dekkoを手動でクローンし、リポジトリ内で `./dekko settings` を実行する。Homebrew利用時は `brew install aryan-techie/tap/dekko` に続き `dekko settings` を実行する方法も記載されている。3. ブラウザーの設定画面でアプリやWebサイトを選択し、Applyを押す。4. iPhone・iPadの場合は追加ボタンから画像を読み取り、コードを入力する。

## 変更履歴

- 2026-12-25: 初回登録

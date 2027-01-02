---
name: "OpenScreens"
genre: "other"
url: "https://github.com/burakgon/OpenScreens"
repo: "burakgon/OpenScreens"
license: "GPL-3.0"
stars: 911
language: "Swift"
created: "2026-11-10"
updated: "2027-01-01"
forks: 103
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 18978
archived: false
flags: ["unverified"]
risk_notes: "投稿の「無料」は全機能が無制限であるとの意味ではない。READMEによると、Mac版は無料・無制限、iPhone/iPad版は自前ビルドなら無制限で、App Store版はHigh Performanceが1日20分まで。Proの価格は月額・年額・買い切りの選択肢があるとされるが、金額はこのREADME本文では確認できない。Windows/Linux/Raspberry Piへの接続、縦画面向けデスクトップ、Tailscale機器の表示、ドラッグによるファイル転送など投稿記載の個別機能は、提示されたREADME抜粋では確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/0xGky/status/2130222097465307609"]
fetched_at: "2027-01-02T01:37:37.008344+00:00"
---

# OpenScreens

## 出来ること

- MacをiPhone、iPad、別のMacから操作できる。READMEはMac接続についてAppleのScreen Sharingと同様の接続、高性能モード、音声対応を説明している。WindowsへはRemote Desktop、LinuxおよびRaspberry PiへはVNCで接続する説明もある。Linux向けプレビュー版はWindowsへのRemote Desktop接続に対応し、MacとVNCには未対応と記載されている。これらの機能説明はREADMEの記述に基づく。

## 目的・背景

- AppleがiPhone/iPad向けScreen Sharingアプリを提供していないことを背景に、Macをモバイル端末から遠隔操作するオープンソースアプリとしてREADMEが紹介している。READMEはアカウント不要、広告なし、プロジェクト独自サーバーなしと説明する。

## 依存関係

- READMEには、Linuxプレビュー版の実行要件としてGTK 4.12以降が記載されている。Mac版・iPhone/iPad版の追加依存関係は提示されたREADME本文から確認できない。

## 実行条件

- MacアプリはmacOS 15以降。iPhone/iPadアプリはiOS/iPadOS 26以降。Linuxプレビュー版はGTK 4.12以降。Mac版はGitHub Releasesのディスクイメージを取得してApplicationsへ配置する手順がある。Linux版はリリースのtar.gzを展開し、openscreensを実行するかinstall.shを使う。iPhone/iPad版はREADME記載時点でApp Store公開予定とされ、自分でビルドする方法も案内されている。

対応言語: READMEのUI言語バッジは英語・簡体字中国語を示す。機能上の入力・出力言語の対応範囲を示す情報ではない。（出典: https://github.com/burakgon/OpenScreens）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Macで画面共有を有効にし、OpenScreensのNearby一覧から接続先を選ぶ。Linux版はGitHub Releasesから該当tar.gzを取得・展開してopenscreensを起動する。READMEではWindows接続にRemote Desktop、Linux/Raspberry Pi接続にVNCを利用するとしている。

## 変更履歴

- 2027-01-02: 初回登録

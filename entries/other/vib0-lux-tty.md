---
name: "Lux"
genre: "other"
url: "https://github.com/Vib0/lux-tty"
repo: "Vib0/lux-tty"
license: "MIT"
stars: 241
language: "Rust"
created: "2026-12-25"
updated: "2027-01-01"
forks: 18
open_issues: 5
commits_30d: 49
commit_cadence: "daily"
commits_90d: 49
size_kb: 58184
archived: false
flags: ["unverified"]
risk_notes: "Linux版はpreview。READMEによるとWindows配布ファイルはコード署名されていない。投稿にある各OS対応の表現はREADME上ではWindows・macOSが通常提供、Linuxはpreviewとされる。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2138775962582233525"]
fetched_at: "2027-01-01T14:56:03.928176+00:00"
---

# Lux

## 出来ること

- SSH接続とサーバーセッションを管理するターミナルアプリ。READMEにはSFTP、組み込みファイルエディター、Windows限定RDP、VNC（SSH経由のみ）、X11（Windows・Linux）、複数サーバーへの同時入力、Proxmoxゲスト・Docker・Podmanコンテナやtmux/screen/herdrセッションの検出が記載されている。MobaXterm、PuTTY、SecureCRT、mRemoteNG、RDCMan、WinSCP、Ansible、CSV、`~/.ssh/config`からインポートできるが、パスワードはインポートされない。

## 目的・背景

- READMEはLuxをMobaXtermの代替となる、Rust製の高速なSSHターミナル兼セッション管理アプリとして紹介している。作者は数百台のサーバーでも使えること、無料・MITライセンス、アカウント不要、テレメトリーなしと説明している。これらの性能・運用上の主張はREADME記載であり、独立実測ではない。

## 依存関係

- READMEはGhosttyのターミナルエンジン（libghostty）を利用すると記載。ビルド手順にはRustのCargoを使用する。その他の依存関係の詳細はREADME本文に記載されていない。

## 実行条件

- README記載の配布対象はWindows、macOS、Linux（preview）。RDPはWindowsのみ、X11はWindowsとLinuxのみ。Linux配布はpreviewでx86-64のみ。Windowsではセットアップ版またはportable版、macOSではApple silicon/Intel向けDMG、Linuxではdeb・tar.gz・AppImageが案内されている。UIは英語と簡体字中国語。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsはREADMEのLux-Setup.exeまたはportable Lux.exeを入手して起動する。macOSはApple silicon/Intel向けDMGを使うか、README記載のインストールスクリプトをTerminalで実行する。Linux（preview）はインストールスクリプトを実行するか、deb・tar.gz・AppImageを使う。インストールスクリプトの実行はこの確認では行っていない。

## 変更履歴

- 2027-01-01: 初回登録

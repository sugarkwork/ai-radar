---
name: "TailRemote"
genre: "other"
url: "https://github.com/LewisOrton/tailremote"
repo: "LewisOrton/tailremote"
license: "AGPL-3.0"
stars: 5156
language: "C"
created: "2026-12-02"
updated: "2026-12-14"
forks: 410
open_issues: 30
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2816
archived: false
flags: ["unverified"]
risk_notes: "READMEが述べる低遅延・最大120fpsなどの性能は独立に確認していない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/geekbb/status/2132140236377579818"]
fetched_at: "2026-12-15T01:40:05.267834+00:00"
---

# TailRemote

## 出来ること

- 公式READMEは、macOS・Windows・Omarchy（Arch Linux・Hyprland）をホストとし、ブラウザーからTailscaleまたはLAN経由で接続するリモートデスクトップとして説明しています。最大120fpsのハードウェアHEVC、仮想ディスプレイ、リモートアンロックなどもREADMEに記載されています。これらの機能・性能はリポジトリ作者の説明です。

## 目的・背景

- READMEは、大きなクライアントやクラウドアカウント、第三者リレーを必要とする既存方式に対し、小型のネイティブホストとブラウザー接続を提供することを目的として掲げています。

## 依存関係

- READMEによると、映像転送にWebRTCを使い、TailRTCという独自のC実装を採用しています。画面取得・映像エンコードには各OSやハードウェアに応じた仕組みを利用すると説明しています。

## 実行条件

- README記載の条件は、macOS 13.0以降（Apple Silicon）、Windows 10/11（x64）、またはOmarchy（Arch Linux・Hyprland、x86_64）です。Tailscaleモードでは管理コンソールでHTTPS Certificatesを有効にし、閲覧側もtailnetへアクセスできる必要があります。LAN/VPNモードも案内されています。接続にはブラウザーを使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：1) 操作対象のホストにインストールする。macOSはTailRemote.appを/Applicationsへ移し、Screen RecordingとAccessibilityを許可する。Windowsは単体インストーラーを実行する。Omarchyはパッケージを`sudo pacman -U tailremote-*.pkg.tar.zst`で導入し、`systemctl --user enable --now tailremote-host.service`でユーザーサービスを有効にする。2) Tailscale Admin ConsoleでHTTPS Certificatesを有効にするか、LAN/VPNモードを選ぶ。3) ブラウザーで`https://<your-machine>.ts.net:7443`を開くか、TailRemoteのQRコードを読み取る。ファイアウォール等の制約がある場合は、閲覧側からホストへのTCP 7443とUDP通信を許可するようREADMEは案内しています。

## 変更履歴

- 2026-12-15: 初回登録

---
name: "Skykeep"
genre: "other"
url: "https://github.com/YashwanthKamireddi/Skykeep"
repo: "YashwanthKamireddi/Skykeep"
license: "GPL-3.0"
stars: 1106
language: "Rust"
created: "2026-10-20"
updated: "2026-12-17"
forks: 73
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 93126
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2122664800706822435"]
fetched_at: "2026-12-22T23:53:07.370827+00:00"
---

# Skykeep

## 出来ること

- 公式READMEによると、SkykeepはApple Notes、Reminders、Calendar、Contacts、iCloud Drive、iCloud PhotosをWindows・Linux・Android上で利用するアプリです。READMEは、iPhone・iPad・Macとの双方向同期、DriveとPhotosのファイルマネージャー上での利用、iCloud Driveと写真・動画のバックアップ、ファイルのiPhoneへの送信を機能として説明しています。これらの動作・効果はREADMEの説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEは、iCloudのデータを端末内のライブラリに保持し、各アプリをオフラインでも開ける設計と説明しています。Skykeepのサーバー、アカウント、分析機能はなく、Appleなどのサービスと通信すると記載されています。

## 依存関係

- READMEでは、RustエンジンにTauriのウィンドウを組み合わせ、AndroidではUniFFI経由で同じエンジンを使うと説明しています。

## 実行条件

- READMEに記載された対応環境はWindows 10 version 2004以降またはWindows 11（x64・ARM）、Linux、Androidです。Linuxの配布形式としてSnap、COPR、AUR、deb、rpm、AppImageが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsはMicrosoft StoreまたはREADME記載のインストーラーを利用します。LinuxはSnapの場合 `sudo snap install skykeep && sudo snap connect skykeep:password-manager-service`、Fedoraの場合 `sudo dnf copr enable yashonfed/skykeep && sudo dnf install skykeep`、Archの場合 `yay -S skykeep`。debパッケージは `sudo apt install ./Skykeep-linux-amd64.deb`、rpmパッケージは `sudo dnf install ./Skykeep-linux-x86_64.rpm` でインストールする手順がREADMEにあります。

## 変更履歴

- 2026-12-23: 初回登録

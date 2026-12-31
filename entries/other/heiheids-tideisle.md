---
name: "潮生岛 · Tide Isle"
genre: "other"
url: "https://github.com/heiheids/tideisle"
repo: "heiheids/tideisle"
license: "unknown"
language: "Rust"
created: "2026-12-17"
updated: "2026-12-29"
archived: false
flags: ["unverified"]
risk_notes: "READMEのv0.18.34では、作者が許諾可能な本プロジェクト独自のコード・文書・美術・音楽素材をCC BY-NC-SA 4.0に変更したと記載。商用利用不可、改変物は同一または互換ライセンスで共有する条件がある。第三者依存物は別ライセンス。 GitHub APIでライセンスを確認できていません。"
stars: 79
forks: 28
open_issues: 7
size_kb: 58491
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138409800115363920"]
fetched_at: "2026-12-31T03:44:14.424926+00:00"
---

# 潮生岛 · Tide Isle

## 出来ること

- READMEによると、島で農業、釣り、料理をし、作業台から生産ラインへ発展させるサバイバルサンドボックス。いかだで採掘島や村へ航海し、ダンジョンを探索できる。ソロプレイと、ホストを含む最大8人の同一LAN内協力プレイに対応する。

## 目的・背景

- READMEでは、島での生活・建築・探索を一緒に進めるピクセルアートの生存サンドボックスとして紹介されている。

## 依存関係

- RustとMacroquadを使用。READMEのWindowsビルド手順ではRust安定版（2024 edition、MSVC）、Visual Studio C++ Build Tools、Windows SDKが必要。Androidビルドでは追加でJDK 17以上、Android SDK Platform 35、Build-Tools 35.0.0、NDK 27.2.12479018が必要と記載されている。

## 実行条件

- README記載の対象はWindowsとAndroid 7.0以上。WindowsのソースビルドはPowerShell 7.2以上で行う。Androidのビルドスクリプトは、署名保存用の書き込み可能なE:\TideAndroidディレクトリを前提とし、存在しない場合はスクリプト内の署名パス変更が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows PowerShell 7.2以上でRust安定版（2024 edition、MSVC）、Visual Studio C++ Build Tools、Windows SDKを用意し、READMEの手順に従う: `git clone https://github.com/heiheids/tideisle.git`、`cd tideisle`、`cargo build --release --locked --bin tideisle`、` .\target\release\tideisle.exe`。Android向けはJDK・SDK・NDKを追加し、README記載の`rustup target add`、`android/native.ps1`、`android/build.ps1`を実行する。

## 変更履歴

- 2026-12-31: 初回登録

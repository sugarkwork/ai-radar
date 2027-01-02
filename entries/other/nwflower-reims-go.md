---
name: "Reims-Go"
genre: "other"
url: "https://github.com/Nwflower/Reims-Go"
repo: "Nwflower/Reims-Go"
license: "Apache-2.0"
stars: 6126
language: "Go"
created: "2026-11-28"
updated: "2027-01-02"
forks: 489
open_issues: 110
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 13627
archived: false
flags: ["unverified"]
risk_notes: "READMEでは検証の中心はmacOS Tahoe 26とされ、AMD・Intel GPUは十分にテストされていません。投稿にある仮想マシンの復元ポイントやクローン機能は、提供されたREADMEでは確認できません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/fhwofjow51260/status/2129920194986545272"]
fetched_at: "2027-01-02T10:30:49.600232+00:00"
---

# Reims-Go

## 出来ること

- Windows PC上でmacOSを仮想マシンとして実行するツール。READMEによると、reims-vgpuがmacOSのMetalグラフィックスをVulkanに変換し、ディスクリートGPUで実行します。Windowsとのクリップボード・フォルダー共有やファイルのドラッグ＆ドロップに対応します（共有機能にはGuest Toolsが必要）。

## 目的・背景

- Windows PCでmacOSを仮想マシンとして利用するためのプロジェクトです。READMEは、インストール時のダウンロードやディスク準備をGUIから進められる点を紹介しています。

## 依存関係

- READMEの謝辞にはreims-vgpu、OpenCore、Lilu、VirtualSMC、QEMU、Wailsが挙げられています。個別の依存バージョンや全依存関係は、提供されたREADME抜粋からは確認できません。

## 実行条件

- 64ビット版Windows 10または11、BIOSで有効なハードウェア仮想化、Vulkan対応のディスクリートGPU、メモリ16 GB以上、システムドライブ以外に150 GB以上の空き容量が必要とREADMEに記載されています。READMEではmacOS Tahoe 26を中心にテストしたと説明し、AMDおよびIntel GPUは十分にテストされていないとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: GitHub Releasesからexeをダウンロードして実行し、セットアップガイドに従う。アプリで「+」から「Offline installer」を選んでAppleからmacOSをダウンロードし、仮想マシンを起動してキーボードアイコンからインストールします。Setup Assistantで「Exit recovery mode」をクリックし、Guest Tools行の「Install…」からクリップボードとファイル共有を設定します。

## 変更履歴

- 2027-01-02: 初回登録

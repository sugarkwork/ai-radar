---
name: "RetroPie-Setup"
genre: "other"
url: "https://github.com/RetroPie/RetroPie-Setup"
repo: "RetroPie/RetroPie-Setup"
license: "unknown"
stars: 10463
language: "Shell"
created: "2012-07-22"
updated: "2026-11-08"
forks: 1411
open_issues: 92
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 30
size_kb: 24592
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済み情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120139424298418340"]
fetched_at: "2026-11-28T22:40:29.380844+00:00"
---

# RetroPie-Setup

## 出来ること

- Raspberry Pi、Vero4K、ODroid-C1、Ubuntuを実行するPCに、複数のエミュレーターやゲームをセットアップし、EmulationStationをグラフィカルなフロントエンドとして利用するためのスクリプト。Raspberry Pi向けには起動可能なイメージも案内されています。

## 目的・背景

- READMEでは、複数のソフトウェアのセットアップを簡単にするスクリプトとして説明されています。構成要素の詳細やFAQはRetroPie Docsに案内されています。

## 依存関係

- 初回実行時に必要な追加パッケージがインストールされる場合があります。READMEの手順ではAPTリポジトリを更新し、Gitをインストールします。

## 実行条件

- READMEに記載された対象環境は、Raspberry Pi OS上のRaspberry Pi、OSMC上のVero4K、Ubuntu上のODroid-C1またはPCです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- APTを更新し、Gitをインストールしてから、`git clone --depth=1 https://github.com/RetroPie/RetroPie-Setup.git`で取得します。続けて`cd RetroPie-Setup`、`sudo ./retropie_setup.sh`を実行します。Raspberry Piではバイナリまたはソースからの導入が選べ、READMEはバイナリ導入を推奨しています。

## 変更履歴

- 2026-12-04: 初回登録

---
name: "Packet"
genre: "other"
url: "https://github.com/nozwock/packet"
repo: "nozwock/packet"
license: "GPL-3.0"
stars: 1216
language: "Rust"
created: "2025-05-04"
updated: "2026-10-02"
forks: 58
open_issues: 50
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 22
size_kb: 2208
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2131744126773190994"]
fetched_at: "2026-12-27T08:47:01.901938+00:00"
---

# Packet

## 出来ること

- Android端末のQuick Share、またはPacketを使う別端末との間でファイルを無線送受信できます。READMEではQuick Shareプロトコルの部分実装と説明されています。Nautilusファイルマネージャーの連携プラグインも用意されています。

## 目的・背景

- AndroidとLinux間などで無線ファイル転送を行うためのアプリです。READMEによると、実装済みの転送経路はWi-Fi LANのみです。

## 依存関係

- 通信にはBluetoothを有効にし、端末をmDNSが利用できるWi-Fiネットワークに接続する必要があります。Nautilusプラグインを使う場合は、ディストリビューションに応じてPython D-BusとNautilus連携パッケージが必要です。

## 実行条件

- READMEにはFlathubからのFlatpak導入のほか、AURとnixpkgsのパッケージが案内されています。送受信にはBluetoothとmDNS対応のWi-Fi LANが必要です。FlatpakでNautilusからPacketがアクセスできない場所のファイルを送ると失敗することがあり、Flatsealでアクセス権を付与する方法などが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのFlathubリンクからPacketをインストールします。Bluetoothを有効にし、送受信する端末をmDNSが利用できる同じWi-Fiネットワークに接続してファイルを送受信します。Nautilusの右クリック連携を使う場合は、READMEの「Plugin Requirements」にある自分のディストリビューション向けパッケージを導入します。

## 変更履歴

- 2026-12-27: 初回登録

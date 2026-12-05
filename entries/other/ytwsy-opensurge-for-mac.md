---
name: "OpenSurge for Mac"
genre: "other"
url: "https://github.com/YTwsy/OpenSurge-for-Mac"
repo: "YTwsy/OpenSurge-for-Mac"
stars: 2733
forks: 198
open_issues: 7
size_kb: 24016
language: "Go"
created: "2026-06-29"
updated: "2026-11-16"
archived: false
license: "GPL-3.0"
commits_30d: 19
commits_90d: 100
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119824838898700680"]
fetched_at: "2026-11-25T17:32:53.541417+00:00"
---

# OpenSurge for Mac

> 出典の確認日時: 2026-11-25 17:32 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、macOSをSurge風のネットワークゲートウェイ兼コントロール面として使い、登録デバイスごとに出口ポリシーを設定できる。旁路由モード、LAN DHCP接管、独立下流LANの3方式があり、Web GUIではデバイスの通信状況や出口チェーンを確認できる。IPv6接管は実験的機能として説明されている。

## 目的・背景

- 指定した端末だけを手動設定で接続する構成から、LANのDHCPを引き継いで自動接続する構成、独立した下流LANを用意する構成まで、ネットワーク環境に応じて選べるmacOSゲートウェイを提供するプロジェクト。

## 依存関係

- READMEでは、DHCP/DNSにdnsmasq、プロキシエンジンにmihomoを使用すると説明されている。

## 実行条件

- README記載の要件はmacOS 13以降。Apple SiliconとIntel向けのインストールパッケージが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 初回は旁路由モードから始める方法が案内されている。主ルーターのDHCPを有効のままにし、接続する端末に安定したIPv4アドレスを用意して、ゲートウェイとDNSをMacに設定する。DHCP接管モードでは主ルーターのDHCPを停止する必要があり、停止時には復旧手順に従う。詳細はREADMEからリンクされているApp使用ガイドを参照。

## 変更履歴

- 2026-12-05: 初回登録

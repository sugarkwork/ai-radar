---
name: "zapret"
genre: "other"
url: "https://github.com/bol-van/zapret"
repo: "bol-van/zapret"
license: "unknown"
stars: 17897
language: "C"
created: "2016-02-15"
updated: "2026-12-06"
forks: 1340
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 5
size_kb: 20202
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるWindowsの install.bat / start.bat の手順、料金・速度・安定性の主張は、確認したREADME本文では確認できない。READMEはこのリポジトリの版をEOLとし、機能追加を行わないと記載している。現行版として案内される zapret2 は別リポジトリのため、ここでは仕様を流用していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2124598252238770306"]
fetched_at: "2026-12-27T04:35:59.712117+00:00"
---

# zapret

## 出来ること

- READMEでは、第三者サーバーへの接続を必要としないDPI対策ツールとして説明されている。HTTP(S)サイトのブロックや速度低下、TCP・UDPプロトコルのシグネチャ分析によるブロックへの対処を目的とする。

## 目的・背景

- READMEによると、プロジェクトは主にOpenWrt搭載ルーターなどの組み込み機器を対象とし、Linux、FreeBSD、OpenBSD、部分的なmacOS対応と、Windowsでの機能の大部分を説明している。対象はDPIの遮断トリガーを起こしにくくすることで、IPアドレス単位のブロックなどには有効でない場合がある。

## 依存関係

- READMEはLinuxでの構成として、tpwsまたはnfqwsを起動し、iptablesまたはnftablesで対象トラフィックを転送する方法を挙げている。OSや構成により必要な仕組みが異なる。

## 実行条件

- Linuxでは、tpwsはTCP接続をストリーム単位で変更する方式、nfqwsはパケット単位で変更する方式として説明されている。いずれも必要なパラメーターで起動し、iptablesまたはnftablesでトラフィックを振り分ける。READMEはこの版をEOLとし、新機能を追加しないと記載。Windows向けの具体的な手順は確認した本文に含まれていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxでの基本構成は、用途に応じてtpwsまたはnfqwsを必要なパラメーターで起動し、iptablesまたはnftablesで対象トラフィックを振り分けること。READMEは詳細なLinux/OpenWrtおよびWindows向けクイックスタート資料へリンクしているが、その本文は今回の確認資料に含まれていない。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "luci-app-sidestore-loopback"
genre: "other"
url: "https://github.com/taney/luci-app-sidestore-loopback"
repo: "taney/luci-app-sidestore-loopback"
license: "Apache-2.0"
language: "Shell"
created: "2026-12-21"
updated: "2026-12-21"
forks: 12
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 12
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録で、記載された効果やパケット動作は独立検証していない。実際の利用環境での動作・再現性は未確認。"
stars: 134
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135217587202200010"]
fetched_at: "2026-12-22T08:34:21.433499+00:00"
---

# luci-app-sidestore-loopback

## 出来ること

- 公式READMEによると、OpenWrt 25.12以降（fw4 / nftables / APKv3）のLuCIアプリで、`10.7.0.1`宛ての通信をルーター上で送信元端末へ反射する。SideStoreやLocusの利用時にiPhone上でlocaldevVPNを動かさず、iOSのVPNスロットをWireGuardなどに空けられるとしている。

## 目的・背景

- READMEは、SideStoreやLocusがiOSの`remotepairingd`（TCP 49152）へネットワーク経由に見える接続を行うため、従来はlocaldevVPNがiPhone上で`10.7.0.1`宛て通信を反射していたと説明する。本アプリはこの反射をOpenWrtルーターのnftablesルールで行う設計。

## 依存関係

- 公式READMEに記載された実行基盤はOpenWrt 25.12以降、fw4、nftables、APKv3。SideStore/Locus側で`10.7.0.1`を使う構成が説明されている。

## 実行条件

- READMEでは、初期状態で機能は無効のためLuCIのServices → SideStore Loopbackで有効化し、Wi-Fi利用時は`br-lan`を対象インターフェースに設定する。WireGuard経由ではWireGuardインターフェースを追加し、端末側AllowedIPsに`10.7.0.1/32`を含め、WireGuard側ファイアウォールで転送を許可する必要があるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OpenWrt 25.12以降のルーターへ公式README記載のv1.0.0-r2 `.apk`を取得し、`apk add --allow-untrusted`で導入する。LuCIのServices → SideStore LoopbackでEnable Loopbackを有効化し、Target IPv4 Addressは通常`10.7.0.1`、InterfacesはWi-Fiなら`br-lan`（WireGuardも使う場合は例として`wg0`）を設定してSave & Apply。`nft list table ip sidestore`でルールを確認し、SideStoreまたはLocusの通信後にpacket counterが増えるか確認する。READMEは`.apk`がOpenWrtのAPKv3形式でAndroid APKではないこと、未信頼鍵のパッケージには`--allow-untrusted`が必要なことも説明している。

## 変更履歴

- 2026-12-22: 初回登録

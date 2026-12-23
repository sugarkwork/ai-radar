---
name: "WireGuard VPN Server Auto Setup Script"
genre: "other"
url: "https://github.com/hwdsl2/wireguard-install"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。投稿の速度・安定性・プライバシーに関する他VPNとの比較はREADMEで裏付けられないため採用しない。"
repo: "hwdsl2/wireguard-install"
stars: 4089
forks: 602
open_issues: 0
size_kb: 766
language: "Shell"
created: "2022-05-20"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 16
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Manorgw/status/2133917703115014515"]
fetched_at: "2026-12-23T10:44:21.968036+00:00"
---

# WireGuard VPN Server Auto Setup Script

## 出来ること

- READMEによると、WireGuardサーバーの自動構築、Windows・macOS・iOS・Android向け設定の生成、QRコード表示、ユーザー管理に対応する。sysctl設定の最適化とIPv4・IPv6の併用も説明されている。

## 目的・背景

- LinuxサーバーでWireGuard VPNを構築し、クライアント設定を管理するためのスクリプト。作者はNyr/wireguard-installを基に、Setup IPsec VPNとの互換性などを改善したと説明している。性能比較の実測結果はREADMEにない。

## 依存関係

- READMEの手順ではBashとwgetを使用する。ダウンロードにはcurlも利用できる。その他の依存パッケージの詳細はREADMEに明記されていない。

## 実行条件

- READMEはUbuntu、Debian、AlmaLinux、Rocky Linux、CentOS、Fedora、openSUSE、Raspberry Pi OSを対象としている。クラウド、VPS、専用サーバーを想定し、sudoを使用する。外部ファイアウォールがある場合は既定のUDP 51820、または指定ポートを開放する。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Linuxサーバーで `wget -O wireguard.sh https://get.vpnsetup.net/wg` を実行する。
2. 内容を確認してから `sudo bash wireguard.sh --auto` で既定設定を使用する。
3. 端末側の設定は[クライアント手順](https://github.com/hwdsl2/wireguard-install/blob/master/docs/clients.md)を参照する。
対話式設定は `sudo bash wireguard.sh`。既存クライアントのQR表示は `sudo bash wireguard.sh --showclientqr [client name]`。

## 変更履歴

- 2026-12-23: 初回登録

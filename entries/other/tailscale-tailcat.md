---
name: "Tailcat"
genre: "other"
url: "https://github.com/tailscale/tailcat"
repo: "tailscale/tailcat"
license: "BSD-3-Clause"
stars: 10539
language: "Go"
created: "2024-10-29"
updated: "2026-11-23"
forks: 496
open_issues: 33
commits_30d: 38
commit_cadence: "daily"
commits_90d: 100
size_kb: 32532
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Sn0wbrave/status/2127061612620116272"]
fetched_at: "2026-11-30T03:37:24.435096+00:00"
---

# Tailcat

## 出来ること

- TailcatはTailscaleのデータプレーンを利用するCLIとGoライブラリです。2台間の通信をWireGuardでエンドツーエンド暗号化し、初期接続はDERPを経由します。可能な場合はNAT traversalで直接のUDP接続に移行します。標準入力・標準出力の転送、TCPポートやUnixドメインソケットの公開、ローカルポートへの転送、SSHサーバーの提供などに使えます。

## 目的・背景

- Tailscaleのコントロールプレーンを使わず、接続情報を任意の帯域外手段で交換して、netcatのようにデータプレーン上で通信することを目的としています。READMEによると、Tailscaleアカウントやroot/admin権限は不要で、ルーティングテーブルやDNSを変更しません。

## 依存関係

- 通信にはDERPリレーを使います。既定のDERP mapは https://tailcat.dev/derpmap.json で、READMEには無料・レート制限付きのDERPリレー、または独自DERPリレーを使えるとあります。

## 実行条件

- CLIはLinux、macOS、Windows、FreeBSD、OpenBSD向けにソースからビルド可能とREADMEに記載されています。配布バイナリやパッケージの対応OSは方式ごとに異なります。ブラウザー版はWebAssemblyの実験的デモで、通信はDERP経由です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 受信側で `tailcat` を起動し、表示された一時アドレスを相手に帯域外で共有します。送信側は `echo hello | tailcat <アドレス>` のように実行します。ポートを公開する場合は受信側で `tailcat serve 8080`、接続側で `tailcat <アドレス> 8080` を実行します。

## 変更履歴

- 2026-12-04: 初回登録

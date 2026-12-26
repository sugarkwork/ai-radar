---
name: "Arman VPN"
genre: "other"
url: "https://github.com/armanlife/arman-vpn-client"
repo: "armanlife/arman-vpn-client"
license: "GPL-3.0"
stars: 2604
language: "Go"
created: "2026-10-18"
updated: "2026-12-22"
forks: 166
open_issues: 28
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 53
size_kb: 6246
archived: false
flags: ["unverified"]
risk_notes: "READMEはMozillaの公式製品ではなく、Mozillaと提携・承認関係もない独立プロジェクトと明記。Firefox Accountごとの月50 GB枠もREADME記載の条件であり、利用条件の詳細や実際の接続品質は独立確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136620532833395051"]
fetched_at: "2026-12-26T06:58:19.908160+00:00"
---

# Arman VPN

## 出来ること

- 公式READMEによると、Firefox Accountを使ってインターネット通信をMozillaのサーバー経由で転送するVPNクライアント。Android、Android TV、Windows、macOS、Linuxに対応し、HTTP/1.1・HTTP/2・HTTP/3、接続先選択、split tunneling、暗号化DNS、TLS fragmentation、上流SOCKS5プロキシなどを案内している。READMEはFirefox Accountごとに月50 GBと記載。

## 目的・背景

- 作者は、Firefox Accountを使ってMozillaのサーバーとFastlyの基盤を経由する無料のオープンソースVPNとして説明している。同じREADMEで、Mozilla製・所有・後援・承認の製品ではなく、Mozillaとは無関係の独立プロジェクトと明記している。

## 依存関係

- READMEの確認範囲では、アプリの依存関係一覧は確認できない。

## 実行条件

- READMEに記載された対象はAndroid、Android TV、Windows、macOS、Linux。各OSの具体的なバージョン要件は確認できない。READMEには各OS向けの配布物と、Linux・macOS用のインストールスクリプトが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するOS向けの配布物をGitHub Releasesから選ぶ。READMEではLinux・macOS向けに `curl -fsSL https://raw.githubusercontent.com/armanlife/arman-vpn-client/main/install.sh | bash` を案内している。

## 変更履歴

- 2026-12-26: 初回登録

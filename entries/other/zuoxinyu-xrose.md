---
name: "Xrose"
genre: "other"
url: "https://github.com/zuoxinyu/xrose"
repo: "zuoxinyu/xrose"
stars: 207
forks: 10
open_issues: 7
size_kb: 86378
language: "Rust"
created: "2026-11-01"
updated: "2026-12-19"
archived: false
license: "GPL-3.0"
commits_30d: 73
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/fhwofjow51260/status/2134631010168180999"]
fetched_at: "2026-12-20T23:15:45.900984+00:00"
---

# Xrose

## 出来ること

- 公式READMEは、sing-boxとXrayの両カーネル、EasyTierとTailscaleを内蔵し、代理と異地ネットワークを同時に使えると説明しています。ルートとDNSの競合を自動処理し、ノードの可用性・遅延・安定性・速度・到達性を評価して、AIサービスやストリーミングの利用可否を検出し、評価に基づいてノードを自動切替する機能も記載されています。これらはREADMEに記された機能説明で、独立した実測結果ではありません。

## 目的・背景

- 代理接続、異地ネットワーク、ノードの健全性評価、接続経路の診断を一つのクロスプラットフォームデスクトップクライアントにまとめるプロジェクトです。READMEでは直連・代理・組網の3モードを案内しています。

## 依存関係

- ソースからビルドする場合、READMEはRust 1.100以上を要求しています。LinuxではGTK3、libxkbcommon、wayland-clientまたはX11の開発ライブラリが必要で、画面スキャン機能にはClang、PipeWire、XCB、XRandR、D-Bus、GBM、EGLの開発ライブラリも必要と記載されています。

## 実行条件

- README記載の対応OSはWindows、macOS、Linuxです。配布形式はmacOSがDMG（Apple Silicon・Intel）、WindowsがZIP（x64・ARM64）、LinuxがAppImageまたは.deb（x86_64・aarch64）、Arch Linuxが.pkg.tar.zst（x86_64）です。初回にTUNまたは異地ネットワークを有効化する場合、案内に従い提権助手を一度インストールします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、macOSは `brew tap zuoxinyu/tap` の後に `brew install --cask zuoxinyu/tap/xrose`、Windowsは `scoop bucket add xrose https://github.com/zuoxinyu/scoop-bucket` の後に `scoop install xrose/xrose` で導入します。手動導入はGitHub Releasesから対象OS・アーキテクチャのパッケージを取得し、初回はカーネルとルールセットを含むfullパッケージを選びます。初回起動は直連モードで、トップバーの「起動」から接続・通信状況を確認できます。ノードは購読またはノード画面でリンク、ファイル、QRコードから追加し、選択後に代理モードへ切り替えます。

## 変更履歴

- 2026-12-20: 初回登録

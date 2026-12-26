---
name: "Ladybird"
genre: "other"
url: "https://github.com/LadybirdBrowser/ladybird"
repo: "LadybirdBrowser/ladybird"
license: "BSD-2-Clause"
stars: 72850
language: "Rust"
created: "2024-05-30"
updated: "2026-12-26"
forks: 3519
open_issues: 929
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 798419
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は主要モジュールをすべて独自開発とするが、READMEは主要ライブラリの多くがSerenityOSから引き継がれたと説明している。また投稿は各タブが個別プロセスとするが、READMEが明記するのは異なるサイトの文書ごとのレンダラープロセス分離。 公式READMEはAlphaソフトウェアと説明し、一部サイトが動作しない場合やクラッシュする場合があるとしている。投稿の「主要モジュールをすべて独自開発」「各タブが個別プロセス」という説明はREADMEの記載と一致しない。READMEではSerenityOS由来の主要ライブラリを挙げ、異なるサイトの文書を別レンダラープロセスで実行すると説明している。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132192078524481730"]
fetched_at: "2026-12-26T22:50:13.799615+00:00"
---

# Ladybird

## 出来ること

- Web標準に基づく独自エンジンのブラウザーを開発するプロジェクト。公式READMEによると、UI、Webコンテンツ描画、ネットワーク、画像デコード、合成、メディア処理などを複数プロセスで扱い、異なるサイトの文書は別々のサンドボックス化されたレンダラープロセスで実行する。

## 目的・背景

- 現代のWeb向けに、完全で実用的なブラウザーを目指している。READMEはAlpha段階であり、動作しないサイトやクラッシュがあり得ると案内している。

## 依存関係

- READMEでは、SerenityOSから引き継いだ主要ライブラリとしてLibWeb、LibJS、LibWasm、LibCrypto/LibTLS、LibHTTP、LibGfx、LibUnicode、LibMedia、LibCore、LibIPCを挙げている。投稿にある依存ライブラリの限定的な列挙はREADMEで確認できない。

## 実行条件

- 公式READMEはLinuxまたはmacOS向けAlpha版のダウンロードを案内し、Linux、macOS、WSL2を使うWindows、および他の多くのUnix系環境で動作すると記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxまたはmacOS向けのAlpha版を公式ダウンロードページから入手する。自分でビルドする場合は、公式READMEからリンクされたビルド手順を参照する。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "RustNet"
genre: "other"
url: "https://github.com/domcyrus/rustnet"
repo: "domcyrus/rustnet"
license: "Apache-2.0"
stars: 5960
language: "Rust"
created: "2025-04-27"
updated: "2026-12-25"
forks: 282
open_issues: 34
commits_30d: 56
commit_cadence: "daily"
commits_90d: 100
size_kb: 64064
archived: false
flags: ["unverified"]
risk_notes: "The X excerpt claims automatic network-path fault diagnosis. The README describes built-in passive diagnostics for listed connection, DNS, and HTTP conditions, but does not establish automatic diagnosis of arbitrary network-path faults. README also lists Docker and Kubernetes attribution; broader container support is described for Docker, Podman, LXC, and Kubernetes. No independent runtime verification is provided."
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2136497447379628150"]
fetched_at: "2026-12-25T19:04:13.154166+00:00"
---

# RustNet

## 出来ること

- READMEによると、Linux、macOS、Windows、FreeBSDでTCP・UDP・QUICの接続をパッシブに監視し、プロセスやコンテナとの対応付け、HTTP/TLS・DNSなどのプロトコル情報表示、接続フィルタリング、PCAP/PCAPNG出力に対応します。ヘッドレスモードではJSON/JSONLの差分を出力できます。READMEは、TCPハンドシェイク失敗、リセット、ゼロウィンドウ停滞、DNS失敗・タイムアウト、平文HTTP 4xx/5xxなどの診断表示も説明しています。これらはREADME記載の機能であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEは、端末から通信中のアプリ、通信先、接続の問題を確認する用途を掲げ、`ss`/`iftop`とWiresharkの間を埋めるツールと説明しています。ネットワークデータはローカルで処理し、アカウント、テレメトリ、クラウド依存はないとしています。なお、既定で有効な逆引きDNSは設定済みDNSリゾルバーへ観測IPを送る場合があり、`--no-resolve-dns`で無効化できるとREADMEに記載されています。

## 依存関係

- READMEによると、WindowsではNpcapが必要です。macOSではPKTAPのプロセスメタデータ取得にsudoを使え、BPFアクセスを設定すればsudoなしでも実行可能（プロセス帰属は`lsof`へフォールバック）とされています。

## 実行条件

- README記載の対応OSはLinux、macOS、Windows、FreeBSDです。パケットキャプチャにはOSごとの権限設定が必要です。Linuxではcapabilities設定またはsudo、macOSではsudoまたはBPFアクセス設定の手順がREADMEに示されています。WindowsではNpcapが必要で、READMEはv1.7.0以降で既定設定をサポートするとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OSに応じたキャプチャ権限を設定した後、READMEのQuick Startに従って`rustnet`を起動します。Linuxはcapabilities設定後またはsudoで実行し、macOSはプロセスメタデータのためsudoで実行できます。主なキー操作は`/`で接続を絞り込み、Enterで詳細表示、`a`でプロセス別にまとめ、`t`で履歴切替、`h`でヘルプ、`q`で終了です。

## 変更履歴

- 2026-12-25: 初回登録

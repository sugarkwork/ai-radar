---
name: "netwatch"
genre: "other"
url: "https://github.com/matthart1983/netwatch"
repo: "matthart1983/netwatch"
license: "MIT"
stars: 4812
language: "Rust"
created: "2026-02-14"
updated: "2026-12-31"
forks: 247
open_issues: 6
commits_30d: 93
commit_cadence: "daily"
commits_90d: 100
size_kb: 489762
archived: false
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/bkdgiffug/status/2137837527612428529"]
fetched_at: "2026-12-31T22:09:26.033753+00:00"
---

# netwatch

## 出来ること

- 端末でネットワーク接続、プロセス別の通信状況、インターフェースの状態を表示。パケットのデコード、表示フィルター、PCAP/PCAPNG出力、TLS 1.2/1.3復号、DNSやtracerouteを含む診断機能を案内しています。Full、Lite、Denseの3表示があり、TUIなしの診断・メトリクス出力コマンドもあります。

## 目的・背景

- READMEでは、マシン上のネットワーク活動と接続元プロセスを端末で確認するツールとして説明されています。

## 依存関係

- ソースからビルドする場合はRustが必要です。Windowsの配布バイナリはNpcapが必要と記載されています。

## 実行条件

- Linux、macOS、Windows、FreeBSDに対応。FreeBSDの配布バイナリは13以降が必要です。通常の表示は権限なしで実行でき、パケットキャプチャには昇格した権限が必要です。Linuxでは権限を限定して付与する方法もREADMEから参照できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `brew install netwatch`（macOS/Linux）、`scoop install netwatch`（Windows、Npcapが必要）、または `cargo install netwatch-tui`。起動は `netwatch`、権限付きキャプチャは `sudo netwatch`、簡易表示は `netwatch --lite`。

## 変更履歴

- 2026-12-31: 初回登録

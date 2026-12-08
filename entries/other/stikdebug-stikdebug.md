---
name: "StikDebug"
genre: "other"
url: "https://github.com/StikDebug/StikDebug"
flags: ["unverified"]
risk_notes: "元投稿が述べる脱獄・TrollStore不要の位置変更手順、およびiOS 17.4以降向け自署ツールとの組み合わせは、このREADMEでは確認できない。位置シミュレーターの実用性・再現性も未確認。"
repo: "StikDebug/StikDebug"
stars: 3444
forks: 349
open_issues: 5
size_kb: 308959
language: "Swift"
created: "2025-03-27"
updated: "2026-12-07"
archived: false
license: "AGPL-3.0"
commits_30d: 11
commits_90d: 60
commit_cadence: "weekly"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/ruyi3699/status/2121000584778232177"]
fetched_at: "2026-12-08T16:40:20.685109+00:00"
---

# StikDebug

## 出来ること

- 公式READMEは、端末のGPS位置をシミュレートする「Location Simulator」を機能として挙げている。READMEには位置変更の具体的な操作手順はない。

## 目的・背景

- 端末上で動作するiOS向けデバッガー／JIT有効化ツール。README記載の機能には、JIT有効化、アプリ起動、ログ表示、プロセス確認、位置シミュレーションなどがある。

## 依存関係

- READMEはツールがideviceを利用すると説明している。JIT有効化には有効なペアリングファイル、SideStore・AltStore等のサイドロードツール、LocalDevVPN等のループバックVPNが必要と記載。

## 実行条件

- README記載の互換性はiOS 17.4–18.xが完全対応、iOS 26.0以降が対応（一部アプリは制限あり）、iOS 17.3以前は非対応。位置シミュレーター自体の個別条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには位置変更の手順はない。参考として、JIT有効化はペアリングファイルを用意し、LocalDevVPNを有効にしてからStikDebugで「Enable JIT」を選び、対象アプリを選択する手順が記載されている。これは元投稿が述べる位置変更の手順ではない。

## 変更履歴

- 2026-12-08: 初回登録

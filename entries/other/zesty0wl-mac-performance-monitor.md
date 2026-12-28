---
name: "Mac Performance Monitor"
genre: "other"
url: "https://github.com/Zesty0wl/mac-performance-monitor"
repo: "Zesty0wl/mac-performance-monitor"
license: "MIT"
stars: 1077
language: "Swift"
created: "2026-07-05"
updated: "2026-12-27"
forks: 43
open_issues: 3
commits_30d: 49
commit_cadence: "daily"
commits_90d: 100
size_kb: 50471
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・プライバシー・互換性は作者の説明に基づき、独立検証はしていない。README上の実行条件はmacOS 15以降・Apple silicon。macOS 27の「Ask About This Mac」は別途記載の条件付き機能。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2131044768381804819"]
fetched_at: "2026-12-28T00:33:53.225182+00:00"
---

# Mac Performance Monitor

## 出来ること

- CPU、メモリ、GPU、ネットワーク、ディスク、バッテリー、センサー値と、それらに関係するプロセスをライブ表示・記録するmacOSアプリ。Explorerで記録済みの時点を選び、最大8プロセスを比較できる。CSV出力、プロセス履歴のtraceファイル共有、プロセスの成長やページング状態などに基づくアラートもREADMEに記載されている。作者は記録データがMac内に保存され、他のMacとペアリングして共有する場合を除き外部送信されないと説明している。

## 目的・背景

- Macの動作が重くなった時点のシステム状態と関連プロセスを後から調べるための、ネイティブmacOSパフォーマンス監視・記録ツール。メニューバーのライブ表示、バックグラウンド記録、必要時に開くウィンドウとして使え、メニューバーと履歴記録には個別の切替がある。

## 依存関係

- READMEにはアプリ利用時の追加依存関係の明記なし。ビルド依存関係はこのREADME抜粋から確認できない。

## 実行条件

- READMEのバッジではmacOS 15以降、Apple silicon対応と記載。macOS 27向けの「Ask About This Mac」機能は別条件として記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall節にある配布版の導入手順を参照。実行中はメニューバー表示と履歴記録をそれぞれ設定でき、Explorerで記録時点を選んで指標やプロセスを比較する。CLIは `mpm help` で案内されている。

## 変更履歴

- 2026-12-28: 初回登録

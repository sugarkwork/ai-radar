---
name: "Sniffnet"
genre: "other"
url: "https://github.com/GyulyVGC/sniffnet"
flags: ["unverified"]
risk_notes: "提供READMEはFeatures末尾で途切れており、通知設定の詳細とOS別の必須依存関係は不明。Wiresharkの完全な代替や低リソース消費は確認できないため、掲載しない。"
repo: "GyulyVGC/sniffnet"
stars: 44153
forks: 2017
open_issues: 57
size_kb: 368888
language: "Rust"
created: "2022-07-31"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 13
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2134144694506406176"]
fetched_at: "2026-12-22T13:48:05.956529+00:00"
---

# Sniffnet

## 出来ること

- ネットワークアダプターの選択、通信のフィルター、PCAPのインポート・エクスポート、他機器が送るIPFIXフローデータの収集・分析に対応。通信量の統計とリアルタイムグラフ、ローカル接続、リモートホストの所在地・ドメイン名・ASN、帯域を使用するプログラムを表示できるとREADMEは説明している。

## 目的・背景

- ネットワーク通信をGUIで把握するための無料オープンソースアプリ。接続を検索・確認し、通信状況を可視化する用途に使える。

## 依存関係

- READMEはOSごとの必須依存関係のインストールを案内している。添付範囲には依存パッケージ名の記載がない。

## 実行条件

- Windows x64・arm64・x86、macOS Apple silicon・Intel、Linux向けDEB・RPM・AppImageの配布リンクがある。OSとCPUに合う配布物を選び、必要な依存関係を用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのDownload表からOS・CPUに合う配布物を取得する。
2. OS別の必須依存関係を確認してインストールする。
3. Sniffnetを起動し、監視するネットワークアダプターを選ぶ。
4. 必要に応じてフィルターを設定し、統計や接続を確認する。

## 変更履歴

- 2026-12-22: 初回登録

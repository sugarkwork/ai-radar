---
name: "MAVSDK"
genre: "other"
url: "https://github.com/mavlink/MAVSDK"
repo: "mavlink/MAVSDK"
license: "BSD-3-Clause"
stars: 966
language: "C++"
created: "2017-06-19"
updated: "2026-11-24"
forks: 665
open_issues: 27
commits_30d: 37
commit_cadence: "daily"
commits_90d: 100
size_kb: 55808
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/RoundtableSpace/status/2119803446295699789"]
fetched_at: "2026-11-25T10:18:42.159638+00:00"
---

# MAVSDK

> 出典の確認日時: 2026-11-25 10:18 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- MAVLink向けの高水準APIを提供するライブラリ群です。READMEでは、同期・非同期API、Linux・macOS・Windows・iOS・Androidへの対応、C++コアとC・Python・Kotlinバインディングを説明しています。Pythonには同期APIとasyncio APIがあります。

## 目的・背景

- MAVLink通信をシンプルなAPIで扱えるようにすることを目指し、各言語向けAPIをproto IDLから定義・生成するとREADMEに記載されています。

## 依存関係

- READMEによると、C・Python・KotlinバインディングはCラッパー経由でC++ライブラリを呼び出す方式で、追加プロセスやgRPC依存はありません。別リポジトリのクライアントはgRPCでmavsdk_serverと通信します。

## 実行条件

- README記載の対応プラットフォームはLinux、macOS、Windows、iOS、Androidです。具体的なビルド・インストール条件は公式ドキュメントの導線を参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからC++のGetting started、ライブラリのインストール・ビルド手順、APIリファレンス、各言語のドキュメントへ進めます。PythonパッケージはPyPIで`mavsdk`として案内されています。

## 変更履歴

- 2026-12-05: 初回登録

---
name: "BonsAI"
genre: "coding-agent"
url: "https://github.com/ojowwalker77/Bonsai"
repo: "ojowwalker77/Bonsai"
license: "unknown"
stars: 149
language: "Swift"
created: "2026-06-16"
updated: "2026-11-17"
forks: 13
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 57
size_kb: 11702
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119566636558766299"]
fetched_at: "2026-11-22T15:17:59.531003+00:00"
---

# BonsAI

> 出典の確認日時: 2026-11-22 15:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- macOS向けの無限キャンバス上で、Markdown対応のテキストカード、図形、矢印、手描き線、LaTeX数式、関数グラフ、チェックリスト、表などを使ってアイデアを整理できる。画面の範囲を画像カードとして取り込み、端末上で文字を読み取る機能もある。ループバック限定のHTTP/MCPサーバーを介し、コーディングエージェントやスクリプトからボードを読み取り、カードの追加・接続・整列などを行える。

## 目的・背景

- 考えをキャンバス上で整理し、コーディングエージェントと同じボードをリアルタイムに扱うためのネイティブmacOSアプリ。

## 依存関係

- アプリはAppKitとSwiftUIで構築。エージェント連携ではHTTP/MCPサーバーを利用する。macOS 26とApple Intelligenceが有効な環境では、取り込んだスクリーンショットの端末上のクリーンアップ処理も利用できる。

## 実行条件

- macOS 14（Sonoma）以降。macOS 26（Tahoe）ではLiquid Glass表示と、Apple Intelligence有効時のスクリーンショットのクリーンアップ処理が追加される。サーバーは127.0.0.1にバインドされ、/health以外のエンドポイントには認証が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからBonsAI.dmgをダウンロードし、開いてBonsAIをApplicationsフォルダへドラッグする。起動後、初回案内またはSettings ▸ Agentsからエージェント向け手順を設定できる。

## 変更履歴

- 2026-12-05: 初回登録

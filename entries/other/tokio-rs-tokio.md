---
name: "Tokio"
genre: "other"
url: "https://github.com/tokio-rs/tokio"
repo: "tokio-rs/tokio"
license: "MIT"
stars: 34263
language: "Rust"
created: "2016-09-09"
updated: "2026-12-27"
forks: 3568
open_issues: 484
commits_30d: 85
commit_cadence: "daily"
commits_90d: 100
size_kb: 18818
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/swapnil_1_618/status/2131314825640779867"]
fetched_at: "2026-12-27T19:31:26.854137+00:00"
---

# Tokio

## 出来ること

- Rustで非同期アプリケーションを構築するためのイベント駆動型・ノンブロッキングI/O基盤。READMEは、マルチスレッドのwork-stealingタスクスケジューラ、OSイベントキュー（epoll、kqueue、IOCPなど）を利用するリアクター、非同期TCP/UDPソケットを主要コンポーネントとして挙げている。

## 目的・背景

- 非同期アプリケーションに必要なランタイム要素を提供する。性能・信頼性・スケーラビリティに関する説明はREADMEに記載されたプロジェクト側の主張であり、ここでは独立に検証していない。

## 依存関係

- READMEの例ではCargo.tomlにtokio 1.55.1を`full`機能付きで追加する。プロジェクト全体の依存関係はREADME本文だけでは特定できない。

## 実行条件

- RustプロジェクトとCargoを使用する。README記載の現在のMSRVはRust 1.85。依存クレートの組み合わせによって実際のMSRVが上がる可能性がある旨もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Cargo.tomlに`tokio = { version = "1.55.1", features = ["full"] }`を追加し、READMEの例のように`#[tokio::main]`を付けた非同期main関数から`TcpListener::bind("127.0.0.1:8080").await?`で待受け、`accept`と`tokio::spawn`で接続を処理する。例は受信データを同じソケットへ書き戻すTCPエコーサーバー。

## 変更履歴

- 2026-12-27: 初回登録

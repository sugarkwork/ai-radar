---
name: "Apache Asyncband"
genre: "other"
url: "https://github.com/apache/asyncband"
repo: "apache/asyncband"
license: "Apache-2.0"
stars: 359
language: "Rust"
created: "2024-10-25"
updated: "2026-12-31"
forks: 75
open_issues: 15
commits_30d: 82
commit_cadence: "daily"
commits_90d: 100
size_kb: 2245
archived: false
flags: ["unverified"]
risk_notes: "投稿で触れているdeslopify skillがこのリポジトリに含まれることや、利用にtokenが必要という条件は、添付READMEから確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/tison1096/status/2126151971992445035"]
fetched_at: "2026-12-31T23:09:02.815376+00:00"
---

# Apache Asyncband

## 出来ること

- async Rust向けに、ロック、条件通知、タスク調整、チャネル、初期化、リソース再利用、負荷制御のための並行処理部品を提供する。READMEはTokio、async-std、smol、独自executorでfutureをpollできると説明している。

## 目的・背景

- 特定のexecutorを選ばずに使える、組み合わせ可能なasync Rust用並行処理部品のコレクション。

## 依存関係

- READMEでは、利用するAPIに対応したCargo featureを有効にする手順を示している。外部依存関係の一覧は添付READMEに記載なし。

## 実行条件

- RustのFutureとWakerの契約に基づく。バッジにはMSRV 1.86とある。アプリケーション側でTokio、async-std、smol、または独自executorを利用できるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- mutex featureを有効にして追加する例は `cargo add asyncband --features mutex`。コード例では `use asyncband::mutex::Mutex;` として `Mutex::new(0)` を作成し、`lock().await` で値を更新する。

## 変更履歴

- 2027-01-01: 初回登録

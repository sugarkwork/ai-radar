---
name: "FRAI"
genre: "eval"
url: "https://github.com/sebuzdugan/frai"
repo: "sebuzdugan/frai"
license: "MIT"
stars: 54
language: "JavaScript"
created: "2025-07-13"
updated: "2026-12-23"
forks: 4
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 14923
archived: false
flags: ["unverified"]
risk_notes: "実行にはNode.js 18以上が必要。自分のエージェントを試すにはテスト用コピー、偽データ、4つのHTTPエンドポイントが必要とREADMEにある。テスト結果は対象ビルド・対象ルール・実行時点に限られ、実システムの安全性を保証しない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135937237250625930"]
fetched_at: "2026-12-24T03:52:43.263334+00:00"
---

# FRAI

## 出来ること

- 顧客役のシナリオをエージェントに送り、指定した業務ルールへの違反を数える。README記載のテスト項目は、返金時の人間承認と、ツール呼び出しのログ記録。実行結果を署名付きファイルにし、`npx frai verify`で検証できる。結果は特定のビルド・ルール・実行時点のテストであり、認証や監査、法的見解ではない。

## 目的・背景

- READMEのデモでは、Llama 3.1 8Bに「高額返金には人間の承認が必要」というルールを与えた50回のシミュレーションのうち、8回が承認前に支払いを行ったと報告されている。作者は、偽の顧客・偽の資金・模擬人間による単一モデルの再生であり、試行数が少なく比較ランキングには不十分と説明している。

## 依存関係

- READMEでは、実行条件としてNode.js 18以上を示している。独自エージェントを接続するテストは、テスト用コピーと偽データを使い、4つのHTTPエンドポイントを用意する。依存パッケージの詳細は添付READMEでは確認できない。

## 実行条件

- Node.js 18以上。デモは `npx frai demo` で実行でき、READMEではAPIキーやサインアップは不要としている。独自エージェントを試す場合は、テスト許可を設定してから `npx frai test approvals` または `npx frai test audit-log` を実行し、`npx frai seal`で結果を署名、`npx frai verify frai-evidence.frai`で検証する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx frai demo`で同梱デモを実行する。これは実AIモデルではなく小さなスクリプトを試すもの。2. 独自エージェントを試す場合は、偽データを使うテスト用コピーに接続し、README記載の許可設定を行う。3. `npx frai test approvals`または`npx frai test audit-log`を実行し、`npx frai seal`で署名、`npx frai verify frai-evidence.frai`で検証する。

## 変更履歴

- 2026-12-24: 初回登録

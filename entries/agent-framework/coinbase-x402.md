---
name: "x402"
genre: "agent-framework"
url: "https://github.com/coinbase/x402"
repo: "coinbase/x402"
license: "Apache-2.0"
stars: 192
language: "TypeScript"
created: "2026-04-02"
updated: "2026-12-28"
forks: 315
open_issues: 9
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 2
size_kb: 426538
archived: false
flags: ["unverified"]
risk_notes: "READMEはx402を「すべてのネットワーク（暗号資産・法定通貨）と価値形態に対応することを目指す」と説明しているが、このREADMEだけでは各ネットワーク・通貨の現行対応状況や利用条件までは確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138322724430778496"]
fetched_at: "2026-12-31T17:54:38.403461+00:00"
---

# x402

## 出来ること

- READMEはx402をインターネットネイティブな支払いのオープン標準として説明し、HTTPリソースの支払いフローを示している。クライアントはリソースサーバーから402 Payment Requiredと支払い要件を受け取り、選んだ方式・ネットワークに応じた支払いペイロードを送り、サーバーまたはfacilitatorが検証・決済する。READMEにはTypeScript、Python、GoのSDK案内と、ExpressサーバーおよびFetchクライアントの最小インストール例もある。

## 目的・背景

- READMEによると、x402は既存のHTTP通信に支払いを組み込み、クライアントとリソースサーバーの統合を小さくすることを目標とする。支払い方式は拡張可能で、READMEはexact、upto、batch-settlementを挙げている。

## 依存関係

- READMEに記載された例では、TypeScriptのFetchクライアントは@x402/core、@x402/evm、@x402/svm、@x402/fetchを、Expressサーバーは@x402/core、@x402/evm、@x402/svm、@x402/expressをインストールする。Python例はpip install x402、Go例はgo get github.com/x402-foundation/x402/go/v2。これらはREADME掲載例の依存関係であり、全構成に共通する要件とは限らない。

## 実行条件

- READMEにはTypeScript、Python、GoのSDK導入方法が記載されている。具体的なランタイムやバージョン要件は、提供されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのTypeScript例では、サーバーにpaymentMiddlewareを追加し、対象HTTPルートのacceptsやdescriptionを設定する。詳細な例はREADMEが案内するexamples/および各SDKのガイドを参照する構成。

## 変更履歴

- 2026-12-31: 初回登録

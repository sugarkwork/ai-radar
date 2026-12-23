---
name: "BofAI x402"
genre: "other"
url: "https://github.com/BofAI/x402"
repo: "BofAI/x402"
stars: 62
forks: 17
open_issues: 4
size_kb: 47581
language: "TypeScript"
created: "2026-03-02"
updated: "2026-12-02"
archived: false
license: "MIT"
commits_30d: 21
commits_90d: 94
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/EdrinValecrest/status/2122894441119633428"]
fetched_at: "2026-12-23T12:32:52.595064+00:00"
---

# BofAI x402

## 出来ること

- READMEによると、APIやコンテンツへのアクセスにHTTP 402を利用した決済を組み込める。クライアント、リソースサーバー、決済検証・精算を行うFacilitatorを構成する。TRONとBSCを記載し、EVM統合には公式の@x402/evmを使用する。固定額、上限付き、バッチ精算などの方式を説明している。動作・再現性は未確認（unverified）。

## 目的・背景

- HTTP 402 Payment Requiredを利用し、リクエストごとに決済を検証する設計。READMEではAIエージェント向けの決済処理と、署名による支払承認を説明している。TRON 2.1.6への移行には2.0からのソース変更が必要とされる。

## 依存関係

- TypeScript専用のpnpm/turboモノレポ。SDKは@bankofai/x402-*の個別パッケージとして公開。TRON 2.1.6は公式Core 2.32.0を使用。ウォレット署名にはagent-wallet 3.0以降を使用する構成が示されている。

## 実行条件

- Node.js 24.22.1以上、pnpm 11以上。実際の決済には対象ネットワークに応じたウォレットと資金・ガス条件が必要。TRON本番環境ではTRON_GRID_API_KEYの設定を推奨。READMEにテストネットとしてTRON Nile、Shasta、BSC Testnetが記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのリポジトリ内ビルド手順はtypescriptディレクトリでpnpm install、pnpm buildを実行するもの。TRON Nileの例ではagent-walletを準備し、createClientTronSignerで署名者を作り、ExactTronSchemeをx402Clientに登録してwrapFetchWithPaymentでfetchを包む。サーバーとFacilitatorの構成例はexamples/typescript配下を参照。署名者のウォレット解決は利用環境に合わせて実装する必要がある。

## 変更履歴

- 2026-12-23: 初回登録

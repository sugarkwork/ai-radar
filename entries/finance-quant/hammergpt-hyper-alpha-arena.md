---
name: "Hyper Alpha Arena"
genre: "finance-quant"
url: "https://github.com/HammerGPT/Hyper-Alpha-Arena"
repo: "HammerGPT/Hyper-Alpha-Arena"
language: "Python"
created: "2025-10-27"
updated: "2026-11-03"
license: "Apache-2.0"
archived: false
flags: ["unverified"]
risk_notes: "収益性や「実際に機能する」戦略の独立検証、バックテスト期間・手数料・検証条件は、確認したREADME本文からは確認できない。READMEにはホスト型ログイン等の停止が記載されており、セルフホストでサインインや複数ユーザー機能を使うには独自の認証・認可連携が必要。"
stars: 1223
forks: 282
open_issues: 27
size_kb: 30867
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/RoundtableSpace/status/2122091019449799081"]
fetched_at: "2026-12-19T23:05:40.285195+00:00"
---

# Hyper Alpha Arena

## 出来ること

- 公式READMEでは、HyperliquidとBinance Futuresに対応する暗号資産取引プラットフォームと説明されている。AI Traderは自然言語で記述した戦略に基づく判断、Program TraderはPythonの固定ルールによる取引を想定する。READMEは86の組み込み要因、要因の評価指標、カスタム式エンジン、市場フロー監視を挙げている。これらはREADMEに記載された機能説明であり、独立した性能検証を示すものではない。

## 目的・背景

- READMEは、複数のLLMを使って暗号資産の取引戦略を実行することを目的として説明している。要因分析や市場フローの監視を用い、条件に応じて取引する構成を掲げている。

## 依存関係

- READMEには、Program Traderで取引ルールをPythonコードとして定義すること、OpenAI APIモデルとの互換性が記載されている。詳細な依存パッケージや各モデルの利用条件は、確認したREADME本文では特定できない。

## 実行条件

- READMEはDockerによるワンクリックデプロイを案内し、Hyperliquidではテストネットとメインネット、Binance FuturesではAPIキー認証に対応すると説明している。ホスト型ログイン・登録・会員サービスは停止済みで、サインインや複数ユーザーアクセスが必要なセルフホスト環境では独自の認証・ユーザー管理・認可連携が必要とされる。

対応言語: READMEは製品について英語と中国語をサポートすると記載している。（出典: https://github.com/HammerGPT/Hyper-Alpha-Arena）
日本語対応: 不明。READMEの記載から日本語入力・出力の対応は確認できない。（出典: https://github.com/HammerGPT/Hyper-Alpha-Arena）

## 最短手順

- READMEはDockerによるワンクリックデプロイを掲げているが、確認できた本文には具体的な起動コマンドがない。READMEによればHyperliquidのテストネットはペーパートレード用、メインネットは実取引用で、Binance Futures接続にはAPIキーを使う。

## 変更履歴

- 2026-12-19: 初回登録

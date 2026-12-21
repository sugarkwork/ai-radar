---
name: "Solana Agent Kit"
genre: "agent-framework"
url: "https://github.com/sendaifun/solana-agent-kit"
repo: "sendaifun/solana-agent-kit"
license: "Apache-2.0"
stars: 1788
language: "TypeScript"
created: "2024-11-17"
updated: "2026-05-14"
forks: 914
open_issues: 102
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 22897
archived: false
flags: ["unverified"]
risk_notes: "READMEはトークン取引、発行、DeFi操作などを機能として説明していますが、ここでは実用性・再現性や取引結果を独立検証していません。ウォレット秘密鍵やRPC URL等の扱い、実行時の費用・リスク、各機能の現行対応状況は提示されたREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134820145138954668"]
fetched_at: "2026-12-21T03:18:08.666951+00:00"
---

# Solana Agent Kit

## 出来ること

- 公式READMEは、AIエージェントをSolanaプロトコルに接続するオープンソースのツールキットと説明し、60以上のSolanaアクションを実行できるとしています。例としてトークン取引・発行、資産貸借、ブリッジ、NFT操作、Jupiterスワップ、PumpPortal経由のローンチ、Raydium・Orca・Drift等との連携、価格データ取得を列挙しています。これらはREADMEの機能説明であり、個々の操作の実用性や結果を独立確認したものではありません。

## 目的・背景

- READMEによると、任意のモデルで訓練されたAIエージェントをSolanaに接続し、ブロックチェーン操作を統合するためのツールキットです。LangChainおよびVercel AI SDKとの連携、対話型・自律型モードが記載されています。

## 依存関係

- READMEのQuick Start例は、solana-agent-kit本体と、利用する機能に応じた@solana-agent-kit/plugin-token、plugin-nft、plugin-defi、plugin-misc、plugin-blinksを使います。例ではVercel AI SDK用のcreateVercelAIToolsを読み込んでいます。完全な依存関係一覧は提示されたREADME本文から確認できません。

## 実行条件

- READMEにはNode.js/npmの具体的なバージョンや対応OSの記載は、提示された範囲では確認できません。Quick Start例ではウォレット、任意のSolana RPC URL、OPENAI_API_KEYを設定してSolanaAgentKitを初期化し、利用するプラグインを追加します。READMEの例は秘密鍵文字列をコード内で読み込む形ですが、安全な鍵管理方法はこの資料から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に沿った概要: 1) `npm install solana-agent-kit` を実行する。2) 必要な機能のプラグインをインストールする。3) ウォレット、RPC URL、利用するAIプロバイダーのキーを用意する。4) `SolanaAgentKit`を初期化し、必要なプラグインを`.use(...)`で追加する。5) `createVercelAITools(agent, agent.actions)`等でツールを作成する。これはREADME掲載手順の要約で、実行検証はしていません。秘密鍵やAPIキーの安全な保管、実際の操作に必要な資金・手数料等は別途確認が必要です。

## 変更履歴

- 2026-12-21: 初回登録

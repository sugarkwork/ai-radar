---
name: "Coinbase AgentKit"
genre: "agent-framework"
url: "https://github.com/coinbase/agentkit"
repo: "coinbase/agentkit"
license: "unknown"
stars: 1375
language: "TypeScript"
created: "2024-10-31"
updated: "2026-12-07"
forks: 967
open_issues: 561
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 3
size_kb: 22692
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「ウォレット監視・オンチェーン活動追跡・コントラクト確認」をAgentKitが提供するかは、添付READMEでは確認できない。READMEは、funded walletとfund-moving action providerの組み合わせにより、モデルへ取り込まれた注入テキストがオンチェーン送金につながり得ること、送金の人手承認・支出上限・宛先許可リストをSDKが強制しないことを説明している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/RoundtableSpace/status/2121728631752028298"]
fetched_at: "2026-12-16T15:24:28.414565+00:00"
---

# Coinbase AgentKit

## 出来ること

- READMEでは、AIエージェントに暗号資産ウォレットとオンチェーン操作を提供するツールキットと説明されている。Python/TypeScriptの複数パッケージ、ウォレットプロバイダー、アクションプロバイダー、フレームワーク拡張と作例を含む。添付READMEからは、投稿にあるウォレット監視やコントラクト確認の機能は確認できない。

## 目的・背景

- Coinbase Developer PlatformのAgentKitを使って、AIエージェントをウォレットやオンチェーン操作と連携させる。READMEは、モデルが指示とデータを確実に区別できず、文脈に入るテキストが送金操作に影響し得るリスクを明記している。

## 依存関係

- Node.js手順ではNode.js 22以上、CDP Secret API Key、OpenAI API Keyが必要。Python手順ではPython 3.10以上、Poetry、CDP Secret API Key、OpenAI API Keyが必要。

## 実行条件

- README掲載のNode.js手順は、npm create onchain-agent@latestで雛形を作成し、.env.localにCDPとOpenAIのキー等を設定して.envへ変更、npm install後にnpm run devを実行する。Python手順はpipx run create-onchain-agentで作成し、キーを設定、poetry install後にpoetry run python chatbot.pyを実行する。どちらもREADME記載手順であり、この審査では実行していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js: npm create onchain-agent@latestを実行し、生成されたプロジェクトの.env.localにCDP APIキーID/シークレットとOpenAI APIキー等を設定して.envに変更、npm install、npm run devの順に実行する。Python: pipx run create-onchain-agentを実行し、生成先で.env.localにキー等を設定して.envに変更、poetry install、poetry run python chatbot.pyの順に実行する。

## 変更履歴

- 2026-12-16: 初回登録

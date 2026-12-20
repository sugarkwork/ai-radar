---
name: "AI Agent Lens"
genre: "finance-quant"
url: "https://github.com/roan-maverick/tradingview-indicator-for-ai-agents"
repo: "roan-maverick/tradingview-indicator-for-ai-agents"
license: "MIT"
flags: ["unverified"]
risk_notes: "投稿者が述べたBTC・ETH・SOLの2週間のペーパートレードで6件すべて利益という結果は自己申告で、返信では異論があった。独立検証されておらず、手数料や検証条件も確認できないため、実績としては未確認。"
stars: 483
forks: 85
open_issues: 0
size_kb: 58
language: "unknown"
created: "2026-11-13"
updated: "2026-11-13"
archived: false
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/RoundtableSpace/status/2122174066962387335"]
fetched_at: "2026-12-20T18:15:15.516929+00:00"
---

# AI Agent Lens

## 出来ること

- READMEによると、TradingView上で確定したローソク足の情報をJSONにまとめ、Webhookでエージェントへ送るPine Script v6のインジケーター。ローソク足や直近5本、相場レジーム、EMA・RSI・MACD・ADX・出来高・ボラティリティ、価格構造、主要水準、ロング／ショートスコア、リスク水準などを含む。READMEはLONG／SHORT／WAIT等の判断出力を説明しているが、シグナルの有効性を独立に確認したものではない。

## 目的・背景

- 色や矢印など視覚向けのチャート情報を、AIエージェントが読める構造化データにして渡すことを目的としている。

## 依存関係

- READMEのClaude Code接続例ではPython 3を使用し、「no installs」と記載。公開HTTPSアドレスを用意する例としてcloudflared tunnelを示す。TradingViewのWebhookアラートは有料プランと二要素認証が必要とREADMEに記載されている。

## 実行条件

- TradingViewのチャートにインジケーターを追加し、対象チャートごとに「Any alert() function call」のアラートを作成してWebhook URLを設定する。READMEによるとEssential／Plusプランのアラートは2か月で期限切れとなる。Claude Code接続例では受信プログラムを起動し、同じフォルダーでClaude Codeからプロンプトファイルと受信パケットを読む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のai-agent-lens.pineをTradingViewのPine Editorへ貼り付け、保存してチャートに追加する。2. アラートを開き、Conditionに「AI Agent Lens」→「Any alert() function call」を選択し、Webhook URLを設定して作成する。3. Claude Code例ではリポジトリをcloneし、`python3 examples/webhook_receiver.py --port 8080 --token YOUR_SECRET`で受信側を起動する。別の端末でcloudflared tunnelを起動し、表示されたHTTPSアドレスに`/webhook?token=YOUR_SECRET`を付けたURLをアラートに設定する。4. 同じフォルダーでClaude Codeを起動し、README記載の指示でagent/AGENT_PROMPT.mdとpackets/latest.jsonを読む。

## 変更履歴

- 2026-12-20: 初回登録

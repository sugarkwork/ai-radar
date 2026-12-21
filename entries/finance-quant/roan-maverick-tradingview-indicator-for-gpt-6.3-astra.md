---
name: "TradingView Indicator for GPT-6.3 Astra"
genre: "finance-quant"
url: "https://github.com/roan-maverick/tradingview-indicator-for-GPT-6.3-ASTRA"
repo: "roan-maverick/tradingview-indicator-for-GPT-6.3-ASTRA"
license: "MIT"
stars: 130
language: "Python"
created: "2026-12-13"
updated: "2026-12-13"
forks: 35
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 5723
archived: false
flags: ["unverified"]
risk_notes: "売買シグナルの有効性や収益性は確認できません。READMEのサンプルシグナルは実市場データや実取引ではないと明記されています。投稿にある「最高分・最低コスト」や16個のスキル導入については、このREADMEでは確認できません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/NFT_Chen/status/2134591307456930293"]
fetched_at: "2026-12-21T03:17:03.819742+00:00"
---

# TradingView Indicator for GPT-6.3 Astra

## 出来ること

- READMEによると、Pine Script v6のTradingViewインジケーターが確定足ごとに指標・価格構造・スコア・リスク水準を含むJSONパケットを作成し、アラートのWebhook経由で送信します。Codex、OpenAI API、ノーコード連携、自作ボットでパケットを利用する例も掲載されています。LONG/SHORT等の出力はREADMEの説明であり、シグナルの有効性を示す独立した検証ではありません。

## 目的・背景

- ローソク足チャートの情報をJSONにしてGPT-6.3 Astraへ渡す構成を説明するリポジトリです。READMEは、利用者が最終判断を行う構成として説明しています。

## 依存関係

- README記載のWebhook受信例はPython 3で動作し、追加インストール不要とされています。公開HTTPSアドレスを用意する例としてcloudflaredを挙げています。TradingViewのWebhookアラートには有料プランと二要素認証が必要との記載があります。

## 実行条件

- READMEの例ではTradingViewのPine Editorにインジケーターコードを貼り付けて保存・チャート追加し、`Any alert() function call`のアラートとWebhook URLを設定します。受信側はPython 3で起動し、別端末でトンネルを開始します。Codex連携例は同じフォルダーで`codex -m gpt-6.3-astra`を実行する手順です。README記載の環境での実機動作は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のPineコードをTradingViewのPine Editorへ貼り付け、保存してチャートに追加する。2. `Any alert() function call`を条件にTradingViewアラートを作成し、Webhook URLを設定する。3. READMEの例に従ってPython 3の`examples/webhook_receiver.py`を起動し、別端末でcloudflaredトンネルを開始する。4. Codex連携ではリポジトリ内で`codex -m gpt-6.3-astra`を実行し、`packets/latest.json`を読むよう依頼する。

## 変更履歴

- 2026-12-21: 初回登録

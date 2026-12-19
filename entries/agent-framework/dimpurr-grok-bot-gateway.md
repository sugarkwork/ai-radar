---
name: "Grok Bot Gateway"
genre: "agent-framework"
url: "https://github.com/dimpurr/grok-bot-gateway"
repo: "dimpurr/grok-bot-gateway"
license: "Apache-2.0"
stars: 29
language: "Python"
created: "2026-10-03"
updated: "2026-11-05"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 24
size_kb: 101
archived: false
flags: ["unverified"]
risk_notes: "投稿文が示すテンプレート数・価格・利用状況は、対象リポジトリのREADMEで確認できません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:18:03.183787+00:00"
---

# Grok Bot Gateway

## 出来ること

- READMEによると、ゲートウェイBotの公式webhook経由でBot一覧、会話履歴のページ取得、Botへのメッセージ送信、疎通確認ができます。`ask`は送信後に返信を待つ操作です。結果の返却経路は既定では無効で、必要に応じて設定します。

## 目的・背景

- READMEは、内部トークンやデスクトップアプリのセッションを使わず、公式webhookを使う外部チャネルとして説明しています。固定操作、JSON Schema、ホスト側のリクエスト検証・重複排除、ゲートウェイBotの指示に含まれるプロンプトインジェクション対策を挙げています。ホスト側の操作・対策はBotが指示に従うことに依存するとREADMEに記載されています。

## 依存関係

- 呼び出し側にはbashとcurlが必要です。戻り経路によって追加要件があります。

## 実行条件

- 呼び出し側では`npx skills add dimpurr/grok-bot-gateway`でスキルとクライアントファイルを導入し、`scripts/grokgw`をPATHに置き、webhook URLとキー（またはキー取得コマンド）を設定します。ホスト側ではゲートウェイBotとwebhook routineを作成し、ホストスクリプトと`host.json`を設定します。`tailnet`または`tunnel`を使う場合はoutbox serverも起動します。READMEは各設定の詳細をSKILL.mdに案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 呼び出し側の設定後、`grokgw doctor`で確認し、`grokgw ping`で疎通確認します。続けて`grokgw list`、`grokgw read <agent-id> --limit 20`、`grokgw send <agent-id> "message"`、`grokgw ask <agent-id> "question"`を利用できます。`list`、`read`、`ask`には戻り経路が必要です。

## 変更履歴

- 2026-12-19: 初回登録

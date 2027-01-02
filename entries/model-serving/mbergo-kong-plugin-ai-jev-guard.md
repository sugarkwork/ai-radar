---
name: "kong-plugin-ai-jev-guard"
genre: "model-serving"
url: "https://github.com/mbergo/kong-plugin-ai-jev-guard"
repo: "mbergo/kong-plugin-ai-jev-guard"
stars: 0
forks: 0
open_issues: 0
size_kb: 62
language: "Lua"
created: "2026-12-03"
updated: "2026-12-03"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2129931623193805293"]
fetched_at: "2027-01-02T11:43:11.912881+00:00"
---

# kong-plugin-ai-jev-guard

## 出来ること

- Kong Gateway向けのLuaプラグイン2種類を提供する。`ai-jev-guard`はリクエスト本文からstateを取り出し、設定したtyped questionsをJevの`POST /v1/systemone`へまとめて送り、ルールに応じてblock、allow、tag、routeを行う。`ai-jev-guard-response`は上流の応答を検査し、ルールに応じてblockまたはtagする。READMEは、Jevを文章生成をしない決定モデルとして説明している。

## 目的・背景

- HTTPリクエストや上流応答について、Jevの型付き判定結果をKongのルールで扱うためのプラグイン。READMEによると、応答側プラグインを付けるとKong 3.xではルート上の全応答がバッファされるため、リクエスト側と応答側が別プラグインになっている。応答側プラグインはSSEを検査せず、ストリーミングルートでは使用しないよう案内されている。

## 依存関係

- Kong GatewayとTypeSafe Jevのdecision endpointを利用する。APIキーが必要。導入方法としてLuaRocks、またはプラグインファイルをKong Lua pathへ配置する方法が記載されている。

## 実行条件

- Kongでプラグインを有効化して再起動する。DB-less、decK、Konnect向けの宣言的YAML設定例もある。リクエスト側はSSEストリーミングに対してresponseをバッファしない。応答側は応答をバッファし、SSE応答は検査をスキップするため、ストリーミングルートには付けない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LuaRocksで`luarocks install kong-plugin-ai-jev-guard`を実行し、Kongの`KONG_PLUGINS`または`kong.conf`でプラグインを有効にして再起動する。宣言的設定では`ai-jev-guard`を登録し、`api_key`、`questions`、`rules`を設定する。READMEには、jailbreak判定の質問と閾値に応じてblockするYAML例がある。

## 変更履歴

- 2027-01-02: 初回登録

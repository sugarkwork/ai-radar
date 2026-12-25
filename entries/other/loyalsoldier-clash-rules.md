---
name: "Loyalsoldier/clash-rules"
genre: "other"
url: "https://github.com/Loyalsoldier/clash-rules"
repo: "Loyalsoldier/clash-rules"
license: "GPL-3.0"
stars: 29874
language: "unknown"
created: "2020-07-30"
updated: "2026-12-24"
forks: 2235
open_issues: 16
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 166806
archived: false
flags: ["unverified"]
risk_notes: "READMEではルールセットの対象をClash Premiumカーネル利用環境としている。元投稿にあるSurgeなど他クライアントへの対応は、このリポジトリのREADMEでは確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123663128520958126"]
fetched_at: "2026-12-25T16:40:19.723031+00:00"
---

# Loyalsoldier/clash-rules

## 出来ること

- Clash Premium向けのルールセットを提供。READMEには直連、代理、広告、プライベートネットワーク、Apple、iCloud、Google、GFWList、TelegramのIPアドレスなどのルールファイルが記載されている。

## 目的・背景

- READMEによると、ルールデータの主な出典はLoyalsoldier/v2ray-rules-datとv2fly/domain-list-community。Apple・Googleのリストや中国大陸のIPv4データについても別の出典を挙げている。

## 依存関係

- READMEではルールセットの利用対象をClash Premiumカーネルと説明している。

## 実行条件

- README記載のルールセットはClash Premiumカーネル利用環境向け。GitHub Actionsで毎日北京時間6:30にビルドすると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Clash設定ファイルのrule-providersにルールファイルのURL、type、behavior、path、intervalを設定し、rulesからプロバイダーを参照する。READMEにはreject、icloud、apple、google、proxy、directなどのYAML設定例がある。

## 変更履歴

- 2026-12-25: 初回登録

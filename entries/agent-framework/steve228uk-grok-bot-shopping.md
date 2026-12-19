---
name: "Grok Bot shopping"
genre: "agent-framework"
url: "https://github.com/steve228uk/grok-bot-shopping"
repo: "steve228uk/grok-bot-shopping"
license: "unknown"
stars: 38
language: "unknown"
created: "2026-08-27"
updated: "2026-08-27"
forks: 9
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 51
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載を確認したもので、実用性や再現性は未確認。Shop Payの購入完了には、Shopへのサインインに加え、Grok Bot接続での支払い許可と支出上限の設定が必要。Shop CLIでの決済完了には加盟店からShop Pay決済手段が返る必要があり、利用可能な決済手段がない場合はShop上での続行手順が案内されている。Stripe Link CLIは米国限定との記載。リポジトリのライセンスは取得情報上 unknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:20:19.710651+00:00"
---

# Grok Bot shopping

## 出来ること

- READMEでは、Grok Bot向けのShopカタログ検索、Shop Pay、注文・配送追跡・返品、UCP/MCP経由の商品検索・カート・チェックアウト、Shopify Ajaxカートでの割引コード確認（チェックアウトなし）、ブラウザーでのStripe Onelink決済を案内している。Shop CLIを使う機能は `npx --yes @shopify/shop-cli` 経由とされる。

## 目的・背景

- Shopify CLIやShop関連の手順をGrok Bot向けのスキルとしてまとめ、Shop Payやカタログ機能などを利用するための手引きとBuyerエージェントのペルソナを提供する構成。

## 依存関係

- READMEでは、Shop CLI利用時に `npx --yes @shopify/shop-cli` を使い、グローバルインストールしないよう指示している。ShopへのサインインにはOSの秘密情報ストレージが必要で、Linuxでは `libsecret-1-0` と `libsecret-1-dev`、macOSではKeychainを挙げている。

## 実行条件

- Shop検索とShop CLIのチェックアウト作成はサインインや支払い予算設定なしでも可能とREADMEに記載。Shop CLIで購入を完了するにはShopへのサインイン、Grok Bot接続での「Allow agent to pay for me」の有効化、支出上限の設定が必要。また、加盟店がShop Payの決済手段を返す必要がある。Stripe Link CLIはREADME上で米国限定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: Grok Botに「Install Grok Bot shopping from https://github.com/steve228uk/grok-bot-shopping Follow INSTALL.md.」と入力する。Shop Pay購入完了を使う場合はShopにサインインし、Shop connectionsでGrok Bot接続を開いて「Allow agent to pay for me」を有効化し、Monthly / Weekly / Totalのいずれかの支出上限と金額を設定する。設定確認コマンドは `npx --yes @shopify/shop-cli auth budget`。

## 変更履歴

- 2026-12-19: 初回登録

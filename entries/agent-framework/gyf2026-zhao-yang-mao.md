---
name: "找羊毛"
genre: "agent-framework"
url: "https://github.com/gyf2026/zhao-yang-mao"
repo: "gyf2026/zhao-yang-mao"
license: "MIT"
stars: 108
language: "Python"
created: "2026-11-01"
updated: "2026-11-07"
forks: 8
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 33
size_kb: 352
archived: false
flags: ["unverified"]
risk_notes: "「実測」と記された比較結果、価格調査の効果、サイト対応状況はREADME作者の記述であり、独立検証は未確認。READMEには無料API枠の探索手順があるが、限限ゲームの探索は確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/WuBistro2/status/2133082136739484112"]
fetched_at: "2026-12-26T04:37:03.926993+00:00"
---

# 找羊毛

## 出来ること

- READMEの説明では、商品価格やクーポンの比較、価格履歴の確認、無料API枠などの情報収集を行い、条件に合う候補を通知用に選別するAgentスキル。対象サイトとして、什么值得买、慢慢买、V2EX、X、Slickdealsなどを列挙している。作者は、全工程を読み取り専用とし、購入・クーポン取得・投稿・フォーム入力は行わないと説明している。

## 目的・背景

- READMEでは、注目商品リストの定期巡回、同一商品の重複通知抑制、価格履歴との比較を通じて、条件に合う割引情報を絞る設計を説明している。通知候補には価格条件や鮮度条件を設け、1回あたりの件数にも上限を設定する。

## 依存関係

- README記載の依存はPython 3.8以上とChromium系ブラウザー。Pythonコードは標準ライブラリのみと説明されている。ブラウザーを使う部分はCDPを利用し、ログインが必要なサイトでは利用者がブラウザー上でログインする手順を案内している。

## 実行条件

- READMEでは、定時巡回にはPCの稼働・ネットワーク接続と、必要に応じてプロキシおよび有効なログイン状態が必要とされる。休止中は巡回されず、再実行もされないと説明している。ブラウザー機能が使えない場合は直結スクリプトで扱える範囲に限られる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリを利用するAgentのskillsディレクトリ等へ配置し、`python3 scripts/doctor.py --plan`で不足項目を確認、`python3 scripts/doctor.py --fix`で安全な初期化を行い、`python3 scripts/doctor.py`で再確認する。その後、`scripts/smzdm_feed.py`、`scripts/v2ex_feed.py`などで情報を取得し、`scripts/assemble.py`から` scripts/pick.py`へ候補を渡す。定時巡回前にブラウザー、プロキシ、ログイン状態も確認する。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "WPAForge"
genre: "other"
url: "https://github.com/wlmosv-png/wpaforge"
repo: "wlmosv-png/wpaforge"
license: "Apache-2.0"
stars: 252
language: "Java"
created: "2026-10-10"
updated: "2026-12-20"
forks: 18
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 71702
archived: false
flags: ["malicious", "unverified"]
risk_notes: "READMEに、候補を使ったWPAパスワード試行と、ASUSの権限昇格・GL.iNet WebDAV越権・TP-Link管理者認証情報回復を含む脆弱性利用モジュールの記載がある。READMEは自分が所有するか、許可を得たネットワークだけで使うよう明記している。 確認結果（公式READMEとの相違）: 元投稿はAndroid 8.0以上を条件としている。READMEは、関連付けによる試行とWPSにはAndroid 11以上が必要と明記しており、この機能条件について食い違う。Android 8〜10で使えるとREADMEが説明する機能は観測、.hc22000/.22000のオフライン照合、辞書管理。 元投稿はAndroid 8.0+を条件として挙げるが、READMEでは関連付けによる試行とWPSにはAndroid 11以上が必要と明記している。Android 8〜10で利用可能とREADMEが説明する機能は観測、.hc22000/.22000のオフライン照合、辞書管理。README記載の機能・効果は独立検証していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/bkdgiffug/status/2123198315865211007"]
fetched_at: "2026-12-24T09:32:19.990073+00:00"
---

# WPAForge

## 出来ること

- READMEでは、SSIDや入力した手掛かりからの候補生成、内蔵または独自辞書を使った接続試行、複数辞書の連続実行、ロック画面中の継続実行、.hc22000/.22000形式のオフライン照合を説明している。WPS候補機能も記載されているが、README自身が実験的で独立検証できないとしている。

## 目的・背景

- READMEは自分のルーターのWPAパスワード確認を用途として掲げ、所有するか許可を得たネットワークだけで使うよう求めている。

## 依存関係

- READMEによると、関連付けによる試行とWPSにはRootおよび`su`、`cmd wifi connect-network`等が必要。.cap/.pcapは直接読み込めず、オフライン照合には`hcxpcapngtool`で22000形式に変換する必要がある。

## 実行条件

- READMEでは、関連付けによる試行とWPSにはAndroid 11以上かつRootが必要と説明。Android 8〜10では観測、.hc22000/.22000のオフライン照合、辞書管理が利用可能と記載している。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、観測ページで対象を選び、破解ページで候補を生成するか辞書を選び、開始するというもの。これはREADME掲載の手順であり、独立した動作確認を示すものではない。

## 変更履歴

- 2026-12-24: 初回登録

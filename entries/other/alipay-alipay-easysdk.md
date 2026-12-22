---
name: "Alipay Easy SDK"
genre: "other"
url: "https://github.com/alipay/alipay-easysdk"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は対応言語にTypeScriptを挙げるが、READMEの「语言支持情况」は初回対応をJava・C#・PHPのみとしている。READMEの他の箇所にはTSの記載もあり、対応範囲を確定できない。 READMEの「言語サポート状況」では初回対応言語をJava・C#・PHPとしており、投稿のTypeScript対応とは食い違う。README冒頭や多言語の説明にはTSの記載もあるため、TypeScriptの対応範囲・利用可能な版は確定できない。README記載の機能・利用例について、実機での動作や現在の配布状況は未確認。"
repo: "alipay/alipay-easysdk"
stars: 1211
forks: 438
open_issues: 83
size_kb: 1953
language: "Java"
created: "2020-02-24"
updated: "2024-06-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2135187314339098895"]
fetched_at: "2026-12-22T05:46:29.524159+00:00"
---

# Alipay Easy SDK

## 出来ること

- 支付宝开放平台のサーバー側APIを、能力・シナリオ別に整理したSDKから呼び出す。READMEには取引作成・照会・返金、当面付、アプリ決済、PC・モバイルWeb決済、OAuthなどの対応APIが掲載されている。

## 目的・背景

- 高頻度の利用場面に合わせてAPIとパラメーターを整理し、サーバーから支付宝开放平台の機能を利用する際の呼び出しを簡潔にすることを目的としている。低頻度のパラメーターやAPI向けに動的拡張や汎用インターフェースも案内されている。

## 依存関係

- READMEは各言語の実装が言語本体のみで開発され、重量級フレームワークを導入しないと説明している。個別言語・版ごとの依存関係は各言語の説明を参照。

## 実行条件

- サーバー側で支付宝开放平台のOpen APIを利用するSDK。READMEの言語サポート状況では初回対応はJava・C#・PHPと記載されている一方、別箇所にはTSの記載もある。TypeScriptの対応範囲や各言語の具体的な実行環境条件は、このREADMEだけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのJava例では `Factory.Payment.Common().create("Iphone6 16G", "202003019443", "0.10", "2088002656718920");` の形で取引作成APIを呼び出す。値はREADME掲載の例であり、実アカウントでの設定や動作は確認していない。

## 変更履歴

- 2026-12-22: 初回登録

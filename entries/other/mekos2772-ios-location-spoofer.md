---
name: "iOS Location Spoofer"
genre: "other"
url: "https://github.com/mekos2772/ios-location-spoofer"
repo: "mekos2772/ios-location-spoofer"
license: "AGPL-3.0"
stars: 4628
language: "JavaScript"
created: "2026-06-30"
updated: "2026-11-27"
forks: 965
open_issues: 37
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 4
size_kb: 6837
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は現在も簡単に使えると主張するが、公式READMEは依存するMITM位置情報の脆弱性が塞がれ、iOS新旧を問わず使用不能で保守停止と説明。 公式READMEは、依存するMITM位置情報の脆弱性がAppleに塞がれ、iOSの新旧バージョンとも使用できず、リポジトリは保守停止と説明している。投稿の現行利用可能という説明と矛盾する。README記載の手順は歴史資料として掲載し、現在の実用性は確認できていないものとして扱う。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/bkdgiffug/status/2121804129131487709"]
fetched_at: "2026-12-17T05:31:15.223630+00:00"
---

# iOS Location Spoofer

## 出来ること

- READMEによると、代理ソフトのHTTPS MITM機能でApple位置情報サービスの応答を書き換え、Wi-Fi・基地局由来のネットワーク位置情報を指定座標に変更するモジュール。GPSハードウェアは変更しない。Shadowrocket、Surge、Loon、Quantumult X、Stash向けファイルを掲載。

## 目的・背景

- READMEは、iPhoneが周囲のWi-Fiや基地局情報をAppleの位置情報サービスへ送り、返された座標をもとに位置を算出する仕組みを説明している。作者は、応答の座標を書き換えて指定地点を返す方式だと説明。ただしREADME冒頭で、依存するMITM位置情報の脆弱性はAppleに塞がれ、現在は使用できず、リポジトリは保守停止と明記している。

## 依存関係

- 利用には対応する代理ソフトのHTTPS解読（MITM）機能と、そのCA証明書のインストールおよび完全信頼設定が必要とREADMEに記載。README記載のNode自主管理用 location-picker/server.js を使う場合はNode.js 24以上が必要。

## 実行条件

- README記載の歴史的な設定手順は、代理ソフトでHTTPS解読を有効にしてCA証明書を信頼し、対応するモジュールを導入・有効化するもの。指定の5ドメインを解読対象に含め、VPNを再接続して位置情報サービスを切り替え、地図アプリで確認する。座標は latitude と longitude のパラメーターで変更できる。README自身が現在は使用不能と説明しているため、現行OS・クライアントでの実行条件は満たされない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順（歴史資料）：1) 代理ソフトのHTTPS解読/MITMを有効化。2) CA証明書をインストールし、証明書信頼設定で完全信頼を有効化。3) 対応クライアント用モジュールを導入して有効化。4) VPNを再接続し、位置情報サービスを切り替える。5) 地図アプリで確認。座標変更例は latitude=39.9042&longitude=116.4074。READMEは、依存する脆弱性が塞がれたため現在は動作しないと告知している。

## 変更履歴

- 2026-12-17: 初回登録

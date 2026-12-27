---
name: "House Control"
genre: "other"
url: "https://github.com/0xProbabillity/house-control"
repo: "0xProbabillity/house-control"
license: "MIT"
stars: 1061
language: "Swift"
created: "2026-10-14"
updated: "2026-12-16"
forks: 156
open_issues: 24
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 55
size_kb: 11681
archived: false
flags: ["unverified"]
risk_notes: "アプリは有料Apple Developer IDで署名・公証されておらず、初回起動時にmacOSの許可操作が必要とREADMEに記載されています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124766146809463052"]
fetched_at: "2026-12-27T09:34:16.749955+00:00"
---

# House Control

## 出来ること

- 公式READMEによると、部屋・壁・ドア・窓・家具をJSONファイルから組み立てた3DモデルをMacのメニューバーやiPhoneで表示できます。照明のオン・オフや調光、エアコンの電源・温度・モード・風速の操作に対応すると説明されています。Smart Life / Tuya、Home Assistant、Philips Hue、Homebridge、Apple Homeの機器を同じ家に混在させられるとしています。ChatGPTやClaudeなどのAIアシスタント向けのプライベートリンクまたはMCP接続もREADMEに記載されています。これらはREADME記載の機能説明で、独立した動作確認を示すものではありません。

## 目的・背景

- READMEでは、家の設備を3Dモデル上で見渡し、対応するスマートホーム機器を一つの画面から操作するアプリとして紹介されています。MacアプリとiPhone・iPadアプリがあり、実機器を接続する前はデモ用の機器を試せると説明されています。

## 依存関係

- README記載のビルド要件は、Swift 5.9以降のXcode Command Line Tools、Node.js 20.19以降または22.12以降です。iPhoneアプリをビルドする場合はXcode 16以降、XcodeGen、iOS 17以降が必要とされています。Mac版はAppKit、iPhone版はSwiftUIのネイティブシェルと、共有のThree.jsウェブUIを使う構成と説明されています。

## 実行条件

- 配布版はmacOS 13 Ventura以降、Apple siliconまたはIntelのMacが対象とREADMEに記載されています。未公証のため初回起動時にmacOSの許可操作が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub ReleasesからHouseControlのDMGを取得し、Applicationsにコピーして起動します。自分でビルドする場合は、公式リポジトリをcloneして `./scripts/build-app.sh` を実行し、生成された `build/HouseControl.app` を開きます。

## 変更履歴

- 2026-12-27: 初回登録

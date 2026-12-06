---
name: "RealWorldMC"
genre: "other"
url: "https://github.com/Teddy563/realworldmc"
repo: "Teddy563/realworldmc"
license: "Apache-2.0"
stars: 266
language: "Java"
created: "2026-10-09"
updated: "2026-10-27"
forks: 12
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 53
size_kb: 19494
archived: false
flags: ["unverified"]
risk_notes: "Google/Cesium等の認証情報が必要で、地図利用に費用が発生する場合があります。料金・利用上限はプロバイダーや利用状況に依存します。READMEによるとmacOS/LinuxではNode.js 22以上が必要で、これらのOSでのゲームプレイ試験は未完了です。他のMinecraftビルドは実験的で機能が少なく、Bedrock・モバイル・Forge・NeoForgeは非対応です。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/dextune/status/2120823920584454575"]
fetched_at: "2026-12-06T18:42:13.027233+00:00"
---

# RealWorldMC

## 出来ること

- Minecraft Java内で実世界の3D景観を飛行・探索し、地名または座標へ移動できます。Street Viewでは矢印に沿った移動、ブロック設置、Mob召喚が可能です。新しいワールドは100か所の地点から開始できます。月・火星の飛行は実験的で、歩ける地表はありません。

## 目的・背景

- Minecraft内で実世界の景観とStreet View写真を探索できるようにするMODです。

## 依存関係

- Minecraft Java 1.21.1、Fabric、Java 21を推奨。既存のFabric環境にJARを導入する場合は対応するFabric APIも必要です。Windows x64版にはサービス実行環境が含まれます。macOS/LinuxではNode.js 22以上が必要です。

## 実行条件

- インターネット接続とGoogleまたはCesiumの利用者自身の認証情報が必要です。ゲーム内Street ViewにはGoogle Map Tiles APIキーが必要で、地図利用料が発生する場合があります。推奨環境はMinecraft Java 1.21.1、Fabric、Java 21です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Releasesから1.21.1用`.mrpack`を取得し、Modrinth AppまたはPrism Launcherに読み込みます。Fabricプロファイルがある場合は対応するJARとFabric APIを導入します。ゲームを起動して初回セットアップ画面でGoogleまたはCesiumを選び、認証情報を設定・接続確認します。保存後、コマンドを有効にしたCreativeワールドを作成し、ワールドタイプに「Real World」を選びます。

## 変更履歴

- 2026-12-06: 初回登録

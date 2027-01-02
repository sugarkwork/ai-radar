---
name: "superdream"
genre: "other"
url: "https://github.com/achimala/superdream"
flags: ["unverified"]
risk_notes: "READMEではプラットフォームをMITライセンスとしていますが、拡張機能や依存関係には個別の条件があると記載されています。素材やビルドの再配布条件は個別資料で確認してください。 GitHub APIでライセンスを確認できていません。"
repo: "achimala/superdream"
stars: 915
forks: 230
open_issues: 61
size_kb: 28341
language: "Swift"
created: "2027-01-01"
updated: "2027-01-02"
archived: false
license: "unknown"
commits_30d: 36
commits_90d: 36
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/nagi_aiwatch/status/2138950422522114255"]
fetched_at: "2027-01-02T03:51:46.624415+00:00"
---

# superdream

## 出来ること

- iOS上でゲームボーイ系のゲームを動かし、対応する拡張パックでは元の画面と3Dワールド表示を切り替えられます。READMEには、3Dシーンの地形・テクスチャ・小物・ライティングを作るEmerald world exporterと、ROMなしでレンダラー移植を試せるtwo-draw mesh sampleが案内されています。

## 目的・背景

- クラシックゲームに現代的なグラフィックスを加えるiOSエミュレーターとして説明されています。READMEではPokémon Emeraldを最初の対象として挙げ、別のGBA/GBCゲームへの対応は、ゲームごとのサポートと対応パックを作る方式としています。

## 依存関係

- README記載のMacビルドには、Apple silicon Mac、Xcode 27.2、Metal toolchain、Python 3.9以降、CMake、XcodeGenが必要です。

## 実行条件

- アプリの実行対象はiOSで、インストール案内ではiOS 18以降のiPhoneが必要です。無料Apple Accountを使う場合は7日ごとにアプリを再署名・更新する必要があるとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Macでビルドする場合は、リポジトリを取得して`./setup`を実行し、`open ios/superdream.xcodeproj`でXcodeプロジェクトを開きます。Xcodeでsuperdreamスキームを選び、アプリターゲットのSigning & Capabilitiesでチームと一意のbundle identifierを設定して、接続したiPhoneでRunします。

## 変更履歴

- 2027-01-02: 初回登録

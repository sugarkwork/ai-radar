---
name: "Rocky"
genre: "other"
url: "https://github.com/pelicanmapping/rocky"
flags: ["unverified"]
risk_notes: "地図データの利用条件はデータソースごとに確認してください。READMEではOpenStreetMapの例に帰属表示を設定しています。"
repo: "pelicanmapping/rocky"
stars: 293
forks: 61
open_issues: 10
size_kb: 23787
language: "C++"
created: "2022-11-10"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 98
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123340504977092991"]
fetched_at: "2026-12-24T22:44:20.877277+00:00"
---

# Rocky

## 出来ること

- 地理画像と標高データを使って2Dまたは3Dの地図を描画します。READMEにはTMS/XYZタイル、ローカルGeoTIFF、標高グリッド、複数画像レイヤーの合成、地物データの読み込み、座標系の変換・照会の例があります。

## 目的・背景

- 地図データは大きく、アプリのメモリに一度に収まらないことがあるため、タイルピラミッドを使う一般的な構成を説明しています。

## 依存関係

- README記載のレンダラー要件はVulkanSceneGraph 1.1.12以降、Vulkan headers 1.3.261以降、Vulkan loaderです。ビルドにはCMake 3.21以降が必要です。

## 実行条件

- WindowsとLinuxに対応。アプリケーションはC++17を使用します。既定ビルドの任意SlughornアダプターにはC++20対応コンパイラーも必要です。WindowsではVulkan SDKとvcpkgを用意してブートストラップし、Linuxではvcpkgまたはパッケージマネージャー経由で依存関係を用意してビルドします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのHello World例では、`rocky::Application`を作成し、`TMSImageLayer`にタイルURLを設定して`app.mapNode->map->add(imagery)`で追加し、`app.run()`を呼びます。CMakeでは`find_package(rocky CONFIG REQUIRED)`を使い、実行ファイルを`rocky::rocky`にリンクします。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "CityEngine SDK"
genre: "3d-motion"
url: "https://github.com/Esri/cityengine-sdk"
repo: "Esri/cityengine-sdk"
license: "Apache-2.0"
stars: 243
language: "unknown"
created: "2013-12-11"
updated: "2026-12-18"
forks: 69
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 48137
archived: false
flags: ["unverified"]
risk_notes: "READMEではSDKバイナリとオフライン文書はリリース添付の別アーカイブとして案内されている。添付アーカイブ固有の利用条件は、提供されたREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124420118998618113"]
fetched_at: "2026-12-26T22:02:40.742177+00:00"
---

# CityEngine SDK

## 出来ること

- CGAルールを初期形状に適用して詳細な3D形状を生成するPRTを、独自の3Dアプリケーションに組み込める。CityEngine向けに追加の3D・画像形式や独自形式を扱うインポーター／エクスポーターも開発できる。リポジトリにはコマンドライン生成例 `prt4cmd` と、STL用エンコーダー／デコーダーの例が含まれる。

## 目的・背景

- CityEngineのプロシージャル形状生成技術を他の3Dアプリケーションで利用するためのSDK。READMEでは、敷地ポリゴンからルールに基づいて建物モデルを生成する例を説明している。

## 依存関係

- README記載の一般要件はCMake 3.27以降。個別サンプルには追加要件がある。対応するCityEngine版のライセンスも必要とされている。

## 実行条件

- README記載の一般要件は、Windows 11 64bitとVisual Studio 2022（MSVC 14.44以降）、またはRed Hat Enterprise Linux 8.x／9.x互換環境とGCC 14.2以降。最新SDKでビルドしたカスタムエンコーダーを読み込むにはCityEngine 2026.1が必要とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、READMEの案内に従ってexample dataをリポジトリ内の`examples`と並ぶ`data`ディレクトリへ展開する。その後、WindowsまたはLinux向け`prt4cmd`のREADMEに従ってビルド・実行する。READMEでは、この手順でプラットフォーム用SDKアーカイブが自動取得されるとしている。

## 変更履歴

- 2026-12-26: 初回登録

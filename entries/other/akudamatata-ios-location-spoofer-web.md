---
name: "iOS-Location-Spoofer-Web"
genre: "other"
url: "https://github.com/akudamatata/iOS-Location-Spoofer-Web"
repo: "akudamatata/iOS-Location-Spoofer-Web"
license: "unknown"
flags: ["unverified"]
risk_notes: "位置偽装が実際に動作するかは独立に確認していません。READMEはiOS 27 beta 6以降について、位置情報コンポーネントの証明書ピンニングによりMITM方式が制限されると説明しています。 GitHub APIでライセンスを確認できていません。"
stars: 1035
forks: 1078
open_issues: 1
size_kb: 892
language: "JavaScript"
created: "2026-07-01"
updated: "2026-09-02"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/ruyi3699/status/2122125244983038100"]
fetched_at: "2026-12-20T05:14:23.298919+00:00"
---

# iOS-Location-Spoofer-Web

## 出来ること

- 作者は、ShadowrocketのHTTPS解読／MITMを使ってAppleの位置情報サービスが返す座標を書き換える、iOS向けGPS模擬位置情報Webパネルとして説明しています。地図上で地点を選ぶ機能、座標入力、位置のお気に入り保存、Cloudflare KVを使う個人向けセルフホスト構成をREADMEに記載しています。これらの機能説明は作者による記述で、実機での動作は独立に確認していません。

## 目的・背景

- READMEでは、個人が専用のWebパネルとルールを自前でホストし、Shadowrocket経由で位置情報を扱う用途として紹介されています。作者は開発テスト、地理位置情報APIのデバッグ、技術学習研究向けとしています。

## 依存関係

- README記載の構成では、Cloudflare PagesとKV名前空間（`SPOOFER_DATA`）、Shadowrocketが必要です。地名検索には任意で高德地图 WebサービスAPIキーを設定でき、未設定時はOpenStreetMap Nominatimを検索の代替として使うと説明されています。地図タイル、標高検索、LeafletとGoogle Fontsの外部サービス利用もREADMEに記載されています。

## 実行条件

- READMEはShadowrocket v2.2.x以降とHTTPS解読・CA証明書の信頼設定を要件として記載しています。iOS/iPadOS 12.0〜26.xおよびiOS 27 beta 1〜5を対応対象として挙げ、iOS 27 beta 6以降は位置情報コンポーネントの証明書ピンニングによりMITM方式が制限されると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCloudflare Pages手順: CloudflareでKV名前空間`SPOOFER_DATA`を作成し、リポジトリをForkしてPagesプロジェクトをGit連携で作成します。Framework presetを`None`、Build commandを`exit 0`、Build output directoryを`public`に設定し、`TOKEN`を設定します。任意で`AMAP_KEY`も追加してデプロイし、PagesのSettings → FunctionsでKV namespace bindingの変数名と名前空間を`SPOOFER_DATA`に設定して再デプロイします。Shadowrocket側は、パネルからモジュールリンクを取得して追加・有効化し、設定のHTTPS解読とHTTP/2 MITMを有効にしてCA証明書を生成・インストール・信頼設定する手順です。詳細な画面操作はREADMEを参照してください。

## 変更履歴

- 2026-12-20: 初回登録

---
name: "iap2loc"
genre: "other"
url: "https://github.com/D1ngtalk/iap2loc"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿の速度変化・転回減速の対応範囲は広く読めるが、READMEの機能表ではiOS本機版のみ対応。 確認結果（公式READMEとの相違）: 投稿のiOS 16+という条件は本機アプリの最低要件。READMEは外部クライアントから旧iOSへの接続も記載。 投稿では速度変化・転回減速を広く利用できるように読めるが、READMEでは速度揺らぎ・転回減速はiOS本機版限定。iOS 16+は本機アプリの最低要件で、外部接続先にはそれ以前のiOSも含まれる。認証成功だけではシステムによる位置の採用は保証されない。"
repo: "D1ngtalk/iap2loc"
stars: 898
forks: 203
open_issues: 12
size_kb: 1628
language: "Swift"
created: "2026-11-11"
updated: "2026-12-14"
archived: false
license: "GPL-3.0"
commits_30d: 6
commits_90d: 26
commit_cadence: "weekly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/fhwofjow51260/status/2134643984190656756"]
fetched_at: "2026-12-20T21:53:59.846743+00:00"
---

# iap2loc

## 出来ること

- READMEによると、指定座標への位置変更、地図選択、地点検索、GPX経路再生が可能。iOS本機版は手描き経路、Appleマップの道路経路、速度揺らぎ、転回減速に対応する。Windows・macOS・Android版はBluetooth経由で別のiOS端末を操作する。CLIはWindows・macOS限定。

## 目的・背景

- 作者は位置情報アプリ開発、経路の再生、自分の端末のテスト用途を挙げている。位置の採用状況は端末側で確認する必要がある。

## 依存関係

- 外部接続にはBluetoothと合法的に取得したMFi認証用の配件身份が必要。bundled版は内蔵身份を使用するとREADMEに記載されている。独自身份はidentity.pk8とcertificate.p7bで管理する。デスクトップ配布版は.NETランタイムを同梱する。GPL-3.0で、バイナリ配布時にはソース提供義務に従う必要がある。

## 実行条件

- iOS本機版はiOS 16以降、未署名IPAの再署名が必要。外部クライアントはWindows 10/11 x64、macOS Apple Silicon/Intel、Android 8以降。macOS版はad-hoc署名でApple Developer ID公証なし。ソースビルドではiOSにmacOSとXcode 15以降、AndroidにJDK 17以降とAndroid SDKが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- iOS本機版はbundled IPAを再署名してインストールし、位置情報を許可する。地図で地点を選ぶか経路を描画・インポートし、「启动定位」を押してシステムの地図で確認する。終了は「停止定位」。外部クライアントでは対応版をインストールし、Bluetoothで対象端末をペアリングする。コンソールで端末を追加して認証後、地点またはGPX経路を指定し「应用修改」を押す。

## 変更履歴

- 2026-12-20: 初回登録

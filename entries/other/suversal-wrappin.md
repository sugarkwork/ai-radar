---
name: "WrapPin"
genre: "other"
url: "https://github.com/suversal/WrapPin"
repo: "suversal/WrapPin"
license: "unknown"
stars: 1496
language: "Swift"
created: "2026-09-14"
updated: "2026-11-30"
forks: 184
open_issues: 8
commits_30d: 27
commit_cadence: "daily"
commits_90d: 100
size_kb: 26973
archived: false
flags: ["unverified"]
risk_notes: "READMEは、すべての第三者アプリがシミュレーション位置を受け入れるとは限らないと説明しています。長時間のロック画面での維持は追加テストが必要で、安定性は保証されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/fhwofjow51260/status/2121582713719185816"]
fetched_at: "2026-12-15T04:36:13.753522+00:00"
---

# WrapPin

## 出来ること

- 公式READMEによると、Appleマップで場所を検索するか、座標を入力するか、地図上で選択して、iPhoneがシステムに報告する位置を設定・移動できます。固定位置、歩行・運転ルートのプレビュー、歩行中の一時停止・再開・目的地変更、地点の保存、セッション終了時の位置復元に対応すると説明されています。すべての第三者アプリで利用できる保証はありません。

## 目的・背景

- iOSの開発者位置シミュレーション経路を使って、開発・品質テスト・個人の責任あるテストで位置を設定するプロジェクトです。READMEでは、IPアドレスやAppleアカウント、App Storeの地域を変更するものではないと説明しています。メンテナーは、Sean HowarthのRoam Controlを元にした非公式のコミュニティ中国語分岐としています。

## 依存関係

- README記載の無料インストール例は、iLoader、SideStore、LocalDevVPN、WrapPinを使います。SideStore初回導入にはMac、WindowsまたはLinuxのコンピューター、データ転送可能なUSBケーブル、Appleアカウントが必要です。LocalDevVPNの代わりに対応するトンネルアプリを使う場合は、README記載の機器通信用設定が必要です。

## 実行条件

- README記載の最低要件はiOS/iPadOS 18.0。開発者モードを有効にし、初回ペアリングが必要です。iOS/iPadOS 18〜26ではコンピューターでRPPairingファイルを生成して読み込み、27以降では端末上で6桁コードを使ってペアリングすると記載されています。標準版はSideStoreなどで署名して導入し、トンネル版は主アプリと拡張の両方にPacket Tunnel権限を持つ署名設定が必要です。

対応言語: READMEは簡体字中国語インターフェースを明記。アプリ機能の対応自然言語一覧は確認できず、日本語対応は不明。（出典: https://github.com/suversal/WrapPin）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの無料導入例では、(1) iPhoneにLocalDevVPNをApp Storeからインストールして接続を許可、(2) iLoaderをコンピューターに導入してiPhoneをUSB接続、(3) iLoaderでAppleアカウントにサインインし「Install SideStore (Stable)」を実行、(4) SideStore公式手順に従って信頼設定、(5) WrapPinのGitHub Releasesから標準版IPAを取得して署名・インストール、(6) iOS/iPadOSのバージョンに応じてペアリング、という流れです。READMEは、出所不明のミラーからIPAを取得しないよう案内しています。

## 変更履歴

- 2026-12-15: 初回登録

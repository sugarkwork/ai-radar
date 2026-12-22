---
name: "RingScope"
genre: "other"
url: "https://github.com/adhikary97/RingScope"
repo: "adhikary97/RingScope"
license: "unknown"
stars: 234
language: "Swift"
created: "2026-12-21"
updated: "2026-12-21"
forks: 62
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 627
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはリポジトリAPIでunknown。READMEにLICENSEファイルの記載はない。READMEの試験報告は作者側の記述で、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135211717487636552"]
fetched_at: "2026-12-22T08:35:04.787240+00:00"
---

# RingScope

## 出来ること

- READMEによると、RingScopeは登録済みのOura RingからBluetoothでデータを読み取り、履歴をiPhoneに保存する。Ouraログイン、クラウド同期、HealthKit、Webサーバーには依存しないと説明されている。機能の説明はREADME記載に基づき、独立検証ではない。

## 目的・背景

- 作者は、Ouraアカウントなしでリングを接続し、端末内の鍵で保護された測定値を読む構成を説明している。READMEではBluetooth接続とアプリ鍵の登録を別手順として扱い、リポジトリの複製や履歴エクスポートでは鍵を移せないとしている。

## 依存関係

- READMEはSwiftUIとCoreBluetoothによる実装と説明し、HealthKitやWebサーバーには依存しないとしている。

## 実行条件

- READMEの接続手順は、iOS 18以降の実機iPhone、Bluetooth有効、リングと対応充電ドックを前提としている。ビルドとインストールはMac上のXcodeで行う案内にリンクしている。READMEの試験対象としてOura Ring 4（firmware 2.9.8）、iOS 27.3が記載されている。既に別アカウントに紐づいたリングでは登録が拒否される場合があり、リセット手順にはリング内データ消去の注意がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの「Building and testing」に従い、アプリを実機iPhoneにインストールする。
2. 対応ドックにリングを置き、リングのくぼみをドックのライトに合わせ、iPhoneを近くに置いてBluetoothを有効にする。他の接続アプリやMacのテスト接続は終了する。
3. RingScopeで「Connect to ring」をタップし、iOSのアクセサリ選択画面でリングを選択して、必要ならBluetoothアクセスやペアリングを許可する。
4. 初回のリングなら「Set up this ring」を選択して鍵登録を試す。既存の鍵がある場合は「Read with saved key」を試す。バッテリーと心拍が「Locked」ならBluetooth応答後も鍵認証が済んでいない状態とREADMEは説明している。
5. ダッシュボードで同期完了、バッテリー表示、Raw recordsの件数増加を確認する。READMEはRing settings → Bluetooth sessionで「Local authentication succeeded」を確認する手順も示す。

リセットはリング内データを消去する可能性があり、動作中のリングには不要とREADMEが注意している。現行ビルドには消去コマンドがないと記載されている。

## 変更履歴

- 2026-12-22: 初回登録

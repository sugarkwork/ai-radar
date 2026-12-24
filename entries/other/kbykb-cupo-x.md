---
name: "CupO-X"
genre: "other"
url: "https://github.com/kbykb/CupO-X"
repo: "kbykb/CupO-X"
language: "Dart"
updated: "2026-12-23"
open_issues: 8
size_kb: 8867
commit_cadence: "daily"
archived: false
flags: ["unverified"]
risk_notes: "README記載の再生機能、対応形式、4Kハードウェアデコード、各種ソース解析・網盤連携などは独立検証していない。公開版には映像・ライブ配信ソースが含まれず、利用者が設定を取り込む必要がある。32ビットAndroid TVでは対応APKの選択が必要。"
stars: 440
forks: 45
created: "2026-12-03"
license: "MIT"
commits_30d: 69
commits_90d: 69
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2135713515336040934"]
fetched_at: "2026-12-24T04:53:42.745177+00:00"
---

# CupO-X

## 出来ること

- 公式READMEによると、CupO-XはmacOS、Windows、iOS、Android、Android TV向けのFlutterアプリで、media_kit（libmpv）を使う。作者は、複数の動画・ライブソース形式の解析、字幕・音声トラック切替、再生速度変更、再生位置の再開、検索、網盤連携などを説明している。公開版は映像・ライブ配信ソースを内蔵せず、利用者が設定を取り込む形式。

## 目的・背景

- READMEでは、CupOシリーズのクロスプラットフォーム版として説明されている。古い32ビット・低メモリAndroid TVで従来型.jarソースを使う場合は、別リポジトリのCupOを案内している。

## 依存関係

- README記載の構成はFlutterとmedia_kit（libmpv）。ビルド環境としてFlutter 3.24以降とDart SDKを挙げ、macOS/iOSはXcodeとCocoaPods、AndroidはJDK 21とAndroid SDK、WindowsはVisual Studio 2022の「Desktop development with C++」を必要としている。

## 実行条件

- READMEはmacOS、Windows、iOS、Android、Android TVを対象としている。Android TVでは32ビット機にarmeabi_v7a、64ビット機にarm64_v8aのAPKを選ぶよう案内。iOS配布物はunsigned IPAで、自署名ツール等によるインストールが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから使用端末に合う配布物を取得する。2. 初回起動後、設定画面などから購読URL、JSON、または同一Wi-Fi上のスマートフォンによるQRコード経由でソース設定を取り込む。3. ソースや個人の網盤設定を追加して利用する。ソースからビルドする場合は、環境を整えて `flutter pub get` を実行し、対象プラットフォームの `flutter build` コマンドを使う。

## 変更履歴

- 2026-12-24: 初回登録

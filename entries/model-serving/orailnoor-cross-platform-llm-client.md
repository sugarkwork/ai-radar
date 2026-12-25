---
name: "PrivateLM"
genre: "model-serving"
url: "https://github.com/orailnoor/cross-platform-llm-client"
flags: ["unverified"]
risk_notes: "完全オフラインはモデル取得後のローカル推論についての説明。クラウド接続とFirebase連携も記載されている。「未審査モデル」の安全性や検閲の有無はREADMEから確認できない。"
repo: "orailnoor/cross-platform-llm-client"
stars: 2989
forks: 568
open_issues: 56
size_kb: 100413
language: "C++"
created: "2026-04-25"
updated: "2026-11-04"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 31
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Manorgw/status/2133355997288611958"]
fetched_at: "2026-12-25T08:39:53.984371+00:00"
---

# PrivateLM

## 出来ること

- READMEによると、AndroidとiOSでローカル推論を利用できる。Webはクラウド専用。GGUFモデルの実行、画像を含む会話、履歴のローカル保存、RAMに応じたコンテキスト設定の推奨に対応する。OpenAI、Anthropic、Gemini、Kimiへの接続も選択できる。タスク管理機能は開発中。

## 目的・背景

- 端末内のLLM推論とクラウドAPIを一つのFlutterクライアントから利用するためのアプリ。READMEはローカル推論とクラウド利用を切り替えられる構成を説明している。

## 依存関係

- Flutter、Dart、GetX、Hive、Dio、package:http、llama_flutter_android、llama.cpp。バックグラウンド処理にはflutter_background_serviceとflutter_local_notifications、プッシュ通知にはFirebase CoreとFirebase Messagingを使用すると記載されている。

## 実行条件

- Flutter SDK 3.3.0以上。Androidのビルド要件はAndroid SDK API 26以上、JDK 17、NDK。対応表ではAndroidのminSdkは28。iOSのローカル推論はMetalを使用すると記載され、RAMの条件からiPadを推奨。Webではローカル推論は利用できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Androidのビルドでは `flutter pub get` の後に `flutter build apk --debug` を実行する。iOSは `flutter pub get`、`cd ios`、`pod install`、`flutter build ios` の順。Webは `flutter pub get`、`flutter build web --release` の順。Androidのリリースビルドでは継続して同じ署名鍵を使用する。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "Median Browser"
genre: "other"
url: "https://github.com/bi-box/Median"
repo: "bi-box/Median"
license: "GPL-3.0"
stars: 755
language: "Java"
created: "2026-07-14"
updated: "2026-12-18"
forks: 51
open_issues: 23
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2242
archived: false
flags: ["unverified"]
risk_notes: "投稿は約300 KBと述べていますが、公式READMEはAPK約510 KBと記載しています。容量の主張はREADMEに合わせて訂正しました。広告フィルタの実効性は選択したルールとサイト実装に依存し、すべてのユーザースクリプトとの互換性も保証されません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2131010823841824818"]
fetched_at: "2026-12-28T01:06:15.545920+00:00"
---

# Median Browser

## 出来ること

- Android System WebViewを使った軽量ブラウザーです。公式READMEによると、ABP/hosts広告フィルタ、サイト別制御、ページ要素の非表示、ユーザースクリプトと一般的なGM/GM4 API、ローカルの暗号化パスワード庫、ダウンロードの一時停止・再開・レジューム、オフライン保存、リーダーモード、システム読み上げ、ウェブページ翻訳、ページ内検索を備えます。ホーム画面の背景・レイアウト・検索入口・よく使うサイトも調整できます。広告フィルタの実際の結果はルール一覧とサイトの実装に依存し、個別の広告やページ機能は手動対応が必要な場合があります。全てのデスクトップ拡張用スクリプトとの互換性は保証されません。

## 目的・背景

- 端末内蔵のAndroid System WebViewに描画を任せ、アプリ本体を小さく保つ設計です。READMEはAPK約510 KBと記載しています。ブックマーク、履歴、パスワード、スクリプト、ダウンロード記録、フィルタルール、オフラインページは既定で端末内に保存されると説明されています。

## 依存関係

- 公式README記載の構成はAndroid System WebView、Java 17、Gradle、Android Gradle Pluginです。データ保護にはAndroid KeystoreとAES-GCMを使用すると記載されています。

## 実行条件

- Android 8.0（API 26）以上。独立したプライバシーウィンドウにはAndroid 9.0（API 28）以上が必要です。ページ描画には端末のAndroid System WebViewを使用します。ローカルビルドにはJDK 17とAndroid SDK 36が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Releasesから`MedianBrowser-2.9.1.apk`を入手し、初回サイドロード時はAndroidの案内に従って、そのAPKを開くアプリに「不明なアプリのインストール」を許可してインストールします。ソースからビルドする場合、JDK 17とAndroid SDK 36を用意し、macOS/Linuxでは`bash ./gradlew lintRelease testReleaseUnitTest assembleRelease`を実行します。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Episteme Reader"
genre: "other"
url: "https://github.com/Aryan-Raj3112/episteme"
repo: "Aryan-Raj3112/episteme"
license: "AGPL-3.0"
stars: 1689
language: "Kotlin"
created: "2026-02-24"
updated: "2026-12-24"
forks: 95
open_issues: 186
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 19
size_kb: 70304
archived: false
flags: ["unverified"]
risk_notes: "投稿の「オフライン版はネットワーク権限を除去」はOSS Offline Android版についてREADMEと一致します。通常のOSS Android版はオンライン対応です。日本語UIの対応状況はREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2136891543814607217"]
fetched_at: "2026-12-27T01:01:17.563166+00:00"
---

# Episteme Reader

## 出来ること

- 公式READMEによると、PDF、EPUB、MOBI/AZW3、FB2、DOCX、ODT/FODT、TXT、Markdown、HTML、コミックアーカイブを読めます。ページ送りや縦スクロール、PDFの複数タブ・リフロー、自動スクロール、PDFへのインク注釈・ハイライト・消去・テキスト注釈、ローカルフォントや文字組みの調整などを備えます。システムのテキスト読み上げにも対応すると説明されています。

## 目的・背景

- Kotlin MultiplatformとComposeで作られた、モバイルおよびデスクトップ向けのオフライン優先・プライバシー重視の文書／電子書籍リーダーです。READMEはエディション間で読書機能のコアを共有し、主な違いを配布経路、ネットワークアクセス、独自のオンラインサービスの有無としています。

## 依存関係

- READMEに記載の主な構成要素は、Kotlin Multiplatform、Compose Multiplatform、AndroidX、Kotlinx Serialization、PdfiumAndroidKt、PDFium、libmobi、Jsoup、Flexmark、Apache Commons Compress、Coil、Media3、Room、Timber、JNAです。

## 実行条件

- READMEではAndroid版とLinux／Windows向けデスクトップ版を案内しています。AndroidはAndroid Studioで`ossDebug`または`ossOfflineDebug`を実行する方法、または`./gradlew assembleOssDebug`でのビルドを記載。デスクトップは`./gradlew :desktopApp:packageReleaseDistributionForCurrentOS`でビルドし、オフライン版は`-PdesktopFlavor=oss`を指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースからビルドする場合は、公式READMEの手順に従いリポジトリをcloneしてディレクトリへ移動し、Androidでは`./gradlew assembleOssDebug`、デスクトップでは`./gradlew :desktopApp:packageReleaseDistributionForCurrentOS`を実行します。AndroidのOSSオフライン版はAndroid Studioで`ossOfflineDebug`を選べます。

## 変更履歴

- 2026-12-27: 初回登録

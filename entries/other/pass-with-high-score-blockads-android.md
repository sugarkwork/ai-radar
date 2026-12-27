---
name: "BlockAds"
genre: "other"
url: "https://github.com/pass-with-high-score/blockads-android"
repo: "pass-with-high-score/blockads-android"
license: "GPL-3.0"
stars: 3151
language: "Kotlin"
created: "2026-02-10"
updated: "2026-12-20"
forks: 201
open_issues: 47
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1138844
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2132085807687332338"]
fetched_at: "2026-12-27T00:42:53.859070+00:00"
---

# BlockAds

## 出来ること

- Android端末で、VPN経由のDNSフィルタリングによりroot権限なしでシステム全体の広告・トラッカー・マルウェアドメインをブロックするとREADMEに記載。root proxy mode、DoH、アプリ別フィルタリング、DNSクエリログ、カスタムブロック／許可ルール、HTTPSフィルタリングにも対応すると説明されている。HTTPSフィルタリングでは、選択したブラウザーの通信に対するMITM、CSSルールやscriptletの注入を説明している。これらはREADMEに記載された機能であり、独立した動作検証は行っていない。

## 目的・背景

- 広告・トラッカー等を端末内のDNSフィルタリングでブロックするAndroidアプリとして公開されている。READMEはデータを端末内に保持し、データ収集をしないと説明している。

## 依存関係

- READMEのビルド要件はAndroid Studio Ladybug以降、JDK 17以降、Android SDK 36（min SDK 24）。Go 1.23以降とgomobileはGo tunnelを変更する場合のみ必要で、通常のビルドではGitHub Releasesからchecksum-pinnedのtunnel.aarを解決すると説明されている。

## 実行条件

- READMEはAndroid向けアプリとして案内し、ビルド要件にAndroid SDKのmin SDK 24を記載している。投稿はAndroid 7.0以上と主張しており、min SDK 24の記載と一致する。

対応言語: READMEはアプリの多言語対応としてEnglish、Vietnamese、Japanese、Korean、Chinese、Thai、Spanishを列挙。（出典: https://github.com/pass-with-high-score/blockads-android）
日本語対応: READMEはアプリの多言語対応言語にJapaneseを含めている。（出典: https://github.com/pass-with-high-score/blockads-android）

## 最短手順

- 利用する場合はREADME記載のF-Droid、IzzyOnDroid、またはGitHub Releasesから入手する。ソースからビルドする場合は、READMEの手順に従いリポジトリをcloneし、Android Studioで開いてGradleを同期し、端末またはエミュレーターで実行する。コマンドラインでは `./gradlew assembleDebug` を実行する。

## 変更履歴

- 2026-12-27: 初回登録

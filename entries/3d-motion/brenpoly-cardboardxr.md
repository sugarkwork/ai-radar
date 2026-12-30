---
name: "CardboardXR"
genre: "3d-motion"
url: "https://github.com/brenpoly/CardboardXR"
repo: "brenpoly/CardboardXR"
stars: 429
forks: 132
open_issues: 7
size_kb: 12839
language: "C#"
created: "2026-10-29"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 7
commits_90d: 24
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2125781142502777322"]
fetched_at: "2026-12-30T01:06:45.101259+00:00"
---

# CardboardXR

## 出来ること

- Google Cardboard形式のビューワー向けに、レンズ歪み補正付きの左右分割立体視を提供する。READMEによると、ARCoreまたはARKitによる6DoF頭部トラッキング、カメラ映像のパススルー、検出した面へのオブジェクト固定、背面カメラによる手のトラッキングとピンチ・把持・ポインティング操作に対応する。

## 目的・背景

- スマートフォンとCardboard形式のビューワーを使うUnityアプリ。READMEには、現代のスマートフォン向けビューワーの3Dプリント用ファイルと、端末寸法に合わせたドアを生成するページへのリンクもある。

## 依存関係

- ソースからのビルドにはUnity 6000.6.8f1とAndroid・iOSビルドモジュールが必要。Androidのビルドスクリプトにはadb、iOSにはApple IDにサインインしたXcodeが必要。

## 実行条件

- 配布アプリの条件は、iPhoneがiOS 15以降、AndroidがARCore対応・Android 10以降・64ビット・Vulkan対応。作者はPixel 9 ProとiPhone 15 Proでテストしたと報告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからダウンロードページを開き、iPhoneではTestFlight版、対応Android端末ではAPKを入手する。ソースからビルドする場合はUnityエディターでプロジェクトを閉じ、Androidでは `zsh Tools/build_and_run.sh`、iOSでは `zsh Tools/ios_build_and_run.sh` を実行する。iOSで自分の端末向けにビルドする場合は、自分のバンドルIDを指定する。

## 変更履歴

- 2026-12-30: 初回登録

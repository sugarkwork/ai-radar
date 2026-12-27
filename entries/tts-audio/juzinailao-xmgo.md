---
name: "XMGO"
genre: "tts-audio"
url: "https://github.com/juzinailao/XMGO"
repo: "juzinailao/XMGO"
license: "AGPL-3.0"
stars: 334
language: "Dart"
created: "2026-12-07"
updated: "2026-12-23"
forks: 32
open_issues: 3
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 18987
archived: false
flags: ["unverified"]
risk_notes: "投稿ではXMGOについて音声をローカル保存できると述べていますが、READMEはダウンロード機能に触れるのみで、保存先や利用条件は確認できません。README記載のiOS 15.0以上の条件を適用します。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2131822643674501549"]
fetched_at: "2026-12-27T07:49:04.618907+00:00"
---

# XMGO

## 出来ること

- READMEによると、推薦・ランキング・カテゴリの閲覧、アルバム・音声・配信者の検索、コレクション管理、収聴履歴、ダウンロード、再生位置からの再開ができます。プレーヤーは再生キュー、速度変更、スリープタイマーに対応します。外観はライト・ダーク・システム設定に追従するモードがあります。

## 目的・背景

- READMEでは、XMGOをFlutterベースの独立したiOS音声クライアントと説明しています。XMPlusの音声関連機能の一部を利用するとしています。

## 依存関係

- ビルドに必要なものとして、READMEはmacOS、Xcode 26（iOS SDKを含む）、Flutter 3.47.9、Dart 3.13.7、CocoaPods 1.16.2を挙げています。

## 実行条件

- README記載の最低対応OSはiOS 15.0です。配布IPAは利用者自身の署名でインストールする必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リリースページからXMGO.ipaを取得し、同じページのXMGO.ipa.sha256でファイルを検証してから、自分の署名を使ってインストールします。ビルドする場合はREADME記載の環境を用意し、`flutter pub get --enforce-lockfile`、`flutter analyze`、`flutter test`、`bash tool/build_ipa.sh`、`tool/audit_ipa.sh`を実行します。

## 変更履歴

- 2026-12-27: 初回登録

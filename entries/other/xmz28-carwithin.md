---
name: "CarWithin"
genre: "other"
url: "https://github.com/xmz28/CarWithin"
repo: "xmz28/CarWithin"
license: "AGPL-3.0"
stars: 1971
language: "Swift"
created: "2026-11-14"
updated: "2026-12-28"
forks: 338
open_issues: 197
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9208
archived: false
flags: ["unverified"]
risk_notes: "README の記述に基づく情報です。対応状況は車種・年式・ファームウェア・接続環境で異なり、README でも実験档は実車確認や安定性の再確認が必要とされています。投稿文の「無線 CarLife」はREADMEにも記載がありますが、投稿文が挙げる車種全体への適用は確認できません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/shenxiankk/status/2130583981766623250"]
fetched_at: "2026-12-28T17:51:22.625298+00:00"
---

# CarWithin

## 出来ること

- README によると、iPhone では CarPlay を実行し、画面をブラウザーや無線 CarLife 対応車載機へ投影できます。Android では端末上の CarLife 画面を受信し、タッチ操作の返送と Wi-Fi Direct によるメーター投影に対応するとされています。

## 目的・背景

- スマートフォン上で車載ナビや音楽を利用し、対応する車載メーターへ画面を出すことを目的とするプロジェクトです。README は、機種や接続状況によって投影画面が停止する課題と、復帰機能の説明も掲載しています。

## 依存関係

- README に明記された条件は、iOS 側が iOS／iPadOS 16.0 以上（arm64）、Android 側が Android 8.0 以上です。Android で同一端末の CarLife を使うには、Mi CarWith や Baidu CarLife+ など互換性のある車聯コンポーネントが必要とされています。iOS は私有インターフェースを使用するとREADMEに記載されています。

## 実行条件

- iOS は unsigned IPA を利用者自身で署名してインストールします。上書き更新では元の Bundle ID と互換性のある署名設定を使うよう案内されています。Android は APK で配布されています。対応車種はメーター寸法やファームウェアも確認するようREADMEが案内し、実験档は実車での確認または安定性の再試験が必要としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- iOS：GitHub Releases から unsigned IPA を取得し、サイドロード用ツールで署名してインストールします。Android：README記載の APK をインストールします。同一端末で CarLife を使う場合は互換コンポーネントが必要です。メーターへ投影する場合は、README の車種別接続手順と互換表で機種・寸法・ファームウェアを確認してください。

## 変更履歴

- 2026-12-28: 初回登録

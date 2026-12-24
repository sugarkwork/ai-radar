---
name: "喵扑（Miaopu）"
genre: "other"
url: "https://github.com/KiritoXDone/Miaopu"
repo: "KiritoXDone/Miaopu"
license: "GPL-3.0"
stars: 161
language: "Kotlin"
created: "2026-08-24"
updated: "2026-12-18"
forks: 6
open_issues: 2
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 99
size_kb: 12586
archived: false
flags: ["unverified"]
risk_notes: "虎扑の赛事データ、ユーザーコメント、画像内の头像・队标など第三者コンテンツはプロジェクトのライセンス対象外。権利条件は各権利者に帰属する。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Manorgw/status/2136066608410104282"]
fetched_at: "2026-12-24T14:29:52.601181+00:00"
---

# 喵扑（Miaopu）

## 出来ること

- 虎扑赛事の赛程、比分、选手评分、技术统计、评论を閲覧できるAndroid向けクライアント。赛事の購読、赛程検索、选手評価の閲覧、评论への返信・点赞に対応。閲覧はログイン不要で、评分・评论・回复・点赞には虎扑アカウントでのログインが必要。ホーム画面ウィジェットは近期赛程用の4×2と単场赛况用の2×2を備える。

## 目的・背景

- 虎扑赛事评分とコミュニティ讨论に焦点を当てた、第三者開発のAndroidクライアント。虎扑公式との提携はない。

## 依存関係

- Kotlin、Jetpack Compose、Miuixを使用。Miuixは上流ソースのサブモジュールに固定されており、GitHub Packagesの認証情報は不要とREADMEに記載。

## 実行条件

- Android 7.0以上。ソースから構築する場合はJDK 21、Android SDK 37.2、Build Tools 37.0.0が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gitと構築環境を用意し、`git clone --recurse-submodules https://github.com/KiritoXDone/Miaopu.git`、`cd Miaopu`、`./gradlew testDebugUnitTest assembleDebug`を実行。デバッグAPKは`app/build/outputs/apk/debug/app-debug.apk`に出力される。

## 変更履歴

- 2026-12-24: 初回登録

---
name: "South+ 第三方 Android 客户端"
genre: "other"
url: "https://github.com/lisarkn/South-_APP"
repo: "lisarkn/South-_APP"
license: "unknown"
stars: 122
language: "Kotlin"
created: "2026-10-16"
updated: "2026-11-02"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 234
archived: false
flags: ["unverified"]
risk_notes: "READMEはライセンスを明記しておらず、GitHub APIでもライセンスはunknownです。利用条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/bkdgiffug/status/2123213918336127283"]
fetched_at: "2026-12-24T13:18:55.658325+00:00"
---

# South+ 第三方 Android 客户端

## 出来ること

- READMEでは、ホーム・版块・帖子の閲覧、検索、ログイン（验证码を含む）、返信・新規投稿・編集、收藏、短消息、付费贴购买、附件・种子のダウンロードを機能として挙げています。また、複数ミラー切替、Cloudflare対応、深色模式、低流量模式、屏蔽规则、離線キャッシュも記載されています。いずれもREADME上の説明であり、個別機能の実機動作は未確認です。

## 目的・背景

- READMEによると、対象の南+には公式APIがなく、Web画面はモバイル利用に不向きなため、KotlinとJetpack ComposeでネイティブAndroidクライアントを開発しています。作者は、公式とは無関係のコミュニティ製ツールであること、通信はユーザー端末からユーザー自身のアカウントで行い、認証情報はローカルに保存されることを説明しています。

## 依存関係

- README記載の技術スタックは Kotlin 2.0、Jetpack Compose（Material 3）、OkHttp、JSoup、Coil、Room、DataStore、Navigation-Compose です。

## 実行条件

- Androidクライアント工程の minSdk は26、targetSdk は35とREADMEに記載されています。ビルドには `south-plus-client` で `./gradlew :app:assembleDebug` または `./gradlew :app:assembleRelease` を実行する手順が示されています。詳しい環境要件は配下のREADME参照とされていますが、その内容は今回の入力には含まれていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、`south-plus-client` ディレクトリで `./gradlew :app:assembleDebug` を実行すると、README記載の手順ではdebug APKをビルドできます。環境要件やミラー設定の詳細は `south-plus-client/README.md` を参照してください。

## 変更履歴

- 2026-12-24: 初回登録

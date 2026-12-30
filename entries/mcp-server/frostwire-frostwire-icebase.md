---
name: "Icebase"
genre: "mcp-server"
url: "https://github.com/frostwire/frostwire-icebase"
repo: "frostwire/frostwire-icebase"
license: "MIT"
stars: 0
language: "C"
created: "2026-12-28"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 61
commit_cadence: "daily"
commits_90d: 61
size_kb: 4012
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/frostwire/status/2138267058324623360"]
fetched_at: "2026-12-30T15:17:58.130939+00:00"
---

# Icebase

## 出来ること

- READMEによると、IcebaseはJavaアプリのクラッシュ・フリーズ報告とリリース監視を行う自ホスト型サーバーです。組み込みMCPサーバーを通じ、coding agentがissueを検索し、スタックを読み、修正後にissueを閉じられると説明されています。クラッシュはまとめてissue化され、新しいビルドでも再発すると再オープンする仕様も記載されています。

## 目的・背景

- Firebaseのクラッシュ報告・リリース監視に代わる、Java開発者向けのオープンソース自ホスト型サービスとしてREADMEで紹介されています。READMEは、利用者のデータを自分の管理するマシンに置き、利用者の追跡や広告目的のデータ収集を避ける設計だと説明しています。これらはREADME上の説明であり、独立した検証結果ではありません。

## 依存関係

- READMEにはSQLiteを内蔵し、PHPやRedisは不要と記載されています。自分でビルドする場合はBlood 0.0.25を取得し、`make fetch`、`make run`を実行する手順が示されています。

## 実行条件

- READMEではサーバー配布物の対象OSをLinux、macOS、Windowsとしています。JavaアプリはSpring Boot 2.7〜4、Servlet、Netty、Swingに対応すると記載されています。AndroidはAPI 26以上で、クラッシュ、UI停止、終了数、アクティブセッションが対象です。実機での動作確認はこの審査では行っていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、配布物をダウンロードして展開し、`./icebase run`を実行します。初回起動時にダッシュボードのアドレス、adminユーザー、パスワード、MCPトークンが表示されます。アプリ追加はダッシュボードのSettings → Apps → Add appから行い、Gradle Kotlin、Gradle Groovy、Mavenの設定案内を選べます。

## 変更履歴

- 2026-12-30: 初回登録

---
name: "SuperTokens Core"
genre: "other"
url: "https://github.com/supertokens/supertokens-core"
flags: ["unverified"]
risk_notes: "README では open-core と説明されているが、ライセンス名・版と各機能の料金条件は取得範囲で確定できない。性能に関する著者の記述は独立実測されていない。 GitHub APIでライセンスを確認できていません。"
repo: "supertokens/supertokens-core"
stars: 15339
forks: 698
open_issues: 171
size_kb: 1062549
language: "Java"
created: "2020-01-05"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 91
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136160980719587560"]
fetched_at: "2026-12-25T05:26:41.125390+00:00"
---

# SuperTokens Core

## 出来ること

- README はパスワードレス、ソーシャル、メール・パスワード、電話・パスワードによるログイン、セッション管理、多要素認証、マルチテナント、ユーザーロール、マイクロサービス認証を挙げている。管理画面ではユーザーのセッション、メタデータ、ロール、アカウント情報を管理できると説明している。

## 目的・背景

- アプリにログインとセッション管理を組み込むための認証基盤。Core は認証ロジックとデータベース操作を担う HTTP サービス。フロントエンド SDK が UI とトークンを扱い、バックエンド SDK が認証 API を提供して Core を利用する。

## 依存関係

- README によると Core は組み込み Tomcat を使用する。アプリとの連携にはバックエンド SDK と独自のデータベースを利用する構成が示されている。配布バイナリと Docker イメージには JDK が付属すると説明されている。具体的なバージョン要件は取得範囲では不明。

## 実行条件

- オンプレミス配置をサポートすると README に記載。Java 製の HTTP サービスとして動作する。OS、必要メモリ、データベースの対応版は取得範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- [公式ガイド](https://supertokens.com/docs/guides)からアプリ構成に合う SDK を選び、バックエンド SDK と Core を接続する。必要に応じてフロントエンド SDK を組み込む。ソースからのビルド手順は[公式 Wiki](https://github.com/supertokens/supertokens-core/wiki/Building-from-source)への案内がある。README 自体には具体的な起動コマンドは掲載されていない。

## 変更履歴

- 2026-12-25: 初回登録

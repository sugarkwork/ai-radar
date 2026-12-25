---
name: "Jev Feedback Triage"
genre: "agent-framework"
url: "https://github.com/danvega/jev-feedback-triage"
flags: ["unverified"]
risk_notes: "Spring AI 2.1.0-RC2はREADME上でリリース候補版。分類確率は実行ごとに変動し得る。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "danvega/jev-feedback-triage"
stars: 2
forks: 1
open_issues: 0
size_kb: 13
language: "Java"
created: "2026-11-13"
updated: "2026-11-13"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123408550374355106"]
fetched_at: "2026-12-25T04:14:23.286656+00:00"
---

# Jev Feedback Triage

## 出来ること

- 顧客メッセージの緊急度、担当チーム（Billing・Technical・Sales）、感情（Unhappy・Neutral・Happy）をJevへの1回の呼び出しで判定する。緊急扱いの閾値は80%。

## 目的・背景

- Spring AIのDecision APIで回答候補を指定し、顧客問い合わせの振り分けを行うサンプル。判定モデルの出力は変動する場合がある。

## 依存関係

- JDK 25以降とTypeSafe APIキーが必要。READMEのテスト構成はJava 25、Spring Boot 4.2.0-RC2、Spring AI 2.1.0-RC2。Jevはspring-ai-systemoneモジュールを使用する。

## 実行条件

- TYPESAFE_API_KEY環境変数を設定する。アプリは8080番ポートで起動する。READMEによればテストは偽のJevを使うためAPIキー不要。OSの指定はREADMEにない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TYPESAFE_API_KEYを設定し、./mvnw spring-boot:runで起動する。requests.httpのリクエストを実行するか、/triageにmessageを含むJSONをPOSTする。

## 変更履歴

- 2026-12-25: 初回登録

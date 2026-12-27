---
name: "Switchboard"
genre: "agent-framework"
url: "https://github.com/gauravlahoti/Switchboard"
repo: "gauravlahoti/Switchboard"
license: "MIT"
stars: 1
language: "Python"
created: "2026-11-17"
updated: "2026-12-17"
forks: 0
open_issues: 2
commits_30d: 61
commit_cadence: "daily"
commits_90d: 68
size_kb: 16558
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能やコスト上の説明は作者による説明で、独立した実機検証は確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124495691871379821"]
fetched_at: "2026-12-27T03:33:20.872534+00:00"
---

# Switchboard

## 出来ること

- JevでIT依頼の判定、権限・範囲の確認、ルーティングを行い、推論が必要と判断された場合にGeminiへ処理を渡す構成。書き込み系ツールの実行前には追加のJev判定を行い、高リスク操作は承認待ちにする。これらはREADMEの説明であり、独立検証済みの結果ではない。

## 目的・背景

- READMEでは、軽量な判定と時間のかかる推論を分け、ガードレールや権限確認を毎回行いつつ、Geminiを必要な場合に限って使う設計としている。コストに関する説明は作者の主張で、実測値は示されていない。

## 依存関係

- README記載の構成要素はGoogle ADK 2.x、TypeSafe Jev、Vertex AI経由のGemini、FastAPI、SSE、uv。Jev用の`TYPESAFE_API_KEY`とGCP認証が必要と記載されている。

## 実行条件

- READMEのQuick startでは`make install`（`uv sync`）後に`make serve`で起動する手順を示す。`.env.example`を`.env`にコピーして値を設定し、`TYPESAFE_API_KEY`と`gcloud auth application-default login`によるGCP認証を用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、READMEのQuick startに従って`.env.example`を`.env`へコピーして必要値を設定。GCPのApplication Default Credentialsを設定し、`make install`、`make serve`の順に実行する。

## 変更履歴

- 2026-12-27: 初回登録

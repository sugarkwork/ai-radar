---
name: "Fujitsu One Compression (OneComp)"
genre: "agent-framework"
url: "https://github.com/FujitsuResearch/OneCompression"
repo: "FujitsuResearch/OneCompression"
license: "MIT"
stars: 776
language: "Python"
created: "2026-03-30"
updated: "2026-12-25"
forks: 30
open_issues: 10
commits_30d: 20
commit_cadence: "daily"
commits_90d: 88
size_kb: 19448
archived: false
flags: ["unverified"]
risk_notes: "投稿者は長文ベンチマークで回答精度99%と述べているが、添付READMEではその数値や測定条件を確認できない。コンテキスト長や推論コストの削減効果もREADMEに定量的な根拠はないため、投稿者の主張として扱う。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/yuma_1_or/status/2130879236353429531"]
fetched_at: "2026-12-28T04:50:04.102719+00:00"
---

# Fujitsu One Compression (OneComp)

## 出来ること

- READMEによると、ARCはエージェントの履歴にある長いツール出力を短い参照に置き換え、元の出力をSQLiteから検索したり、行範囲を指定して正確に取得したりできる。単体のCompactionRunnerのほか、Claude CodeやCodex向けのセットアップコマンド、MCPセッション、Claude Agent SDK、OpenHands、OpenCodeとの統合方法が案内されている。

## 目的・背景

- 長いツール出力を履歴から参照に置き換え、必要な内容を元の保存データから取得するコンテキスト管理方式。投稿者はコンテキスト長と推論コストの削減、および長文ベンチマークでの回答精度99%を主張しているが、READMEではこれらの数値や測定条件を確認できない。

## 依存関係

- READMEではARCのアーカイブにSQLiteを使うと記載されている。その他のARC導入時の依存関係は、添付READMEの記載範囲では確認できない。

## 実行条件

- READMEはOneCompをPythonパッケージとして案内し、ARCの単体利用、Claude Code・Codexへのセットアップ、各エージェント環境との統合を記載している。ARC固有のOSやバージョン要件は、添付READMEの記載範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに掲載されたARCの導入手順は `onecomp-arc install`。Claude CodeとCodexのセットアップを行うと説明されている。

## 変更履歴

- 2026-12-28: 初回登録

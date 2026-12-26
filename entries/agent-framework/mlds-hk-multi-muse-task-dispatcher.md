---
name: "Multi-Muse Task Dispatcher"
genre: "agent-framework"
url: "https://github.com/mlds-hk/multi-muse-task-dispatcher"
repo: "mlds-hk/multi-muse-task-dispatcher"
license: "Apache-2.0"
stars: 13
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-25"
forks: 1
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 348
archived: false
flags: ["unverified"]
risk_notes: "README記載の本番利用実績、タスク処理実績、待機コストや遅延の数値は作者の報告であり、独立した実測として確認していない。Lite版は未実装・未テストとREADMEに明記されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136376196501741776"]
fetched_at: "2026-12-26T04:13:50.283470+00:00"
---

# Multi-Muse Task Dispatcher

## 出来ること

- Museなどのアシスタント間でタスクを割り当て、質問、進捗・完了報告、人へのエスカレーションを扱う。READMEではSelfHost版をGiteaとPython・SQLite製ミドルウェアで動かす構成として説明し、タスク状態管理、依存タスクの自動解放、heartbeat/watchdog、GPU・リソースロック、quota自己申告、回路遮断を挙げている。

## 目的・背景

- 同じ所有者が使う複数アシスタント間のタスク連携を行い、実際に作業があるときだけアシスタントを起動して、起動によるサブスクリプションquota消費を抑える設計。READMEはSelfHost版を作者の組織で運用中と述べている。

## 依存関係

- SelfHost版はGiteaリポジトリと、Python・SQLite製のセルフホスト型ミドルウェアを使用する。READMEではDockerコンテナとして案内している。Lite版の依存関係や実装状況は設計段階として記述されている。

## 実行条件

- SelfHost版はNASまたは小規模サーバー上のGiteaと、プライベートネットワークから到達できるミドルウェアを使う構成。導入手順はREADMEからSelfHost installation guideへ案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- SelfHost版はREADME記載の「installation guide」から導入手順を確認する。READMEのStatus節ではSelfHost版を公開・導入可能としている。Lite版は未実装・未テストのため、利用可能な導入手順として扱わない。

## 変更履歴

- 2026-12-26: 初回登録

---
name: "roborev"
genre: "coding-agent"
url: "https://github.com/kenn-io/roborev"
repo: "kenn-io/roborev"
license: "MIT"
stars: 1883
language: "Go"
created: "2026-01-05"
updated: "2026-12-26"
forks: 194
open_issues: 127
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 34940
archived: false
flags: ["unverified"]
risk_notes: "README添付内容は末尾が途中で切れているため、そこに続くインストール条件は確認できていない。投稿文の「数秒で指摘を表示」等の速度・効果は独立に確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2133066108043436224"]
fetched_at: "2026-12-26T04:46:20.941899+00:00"
---

# roborev

## 出来ること

- コミットごとのバックグラウンドレビュー、TUIおよびローカルのブラウザーUIでのレビュー閲覧、任意のcoding-agent hookによる未解決指摘のセッションへの連携をREADMEが説明している。`roborev fix`は指摘をエージェントに渡して修正・コミットし、`roborev refine`はレビューが通るまで修正と再レビューを反復する機能として記載されている。

## 目的・背景

- AI coding agentがコードを書く間にコミットをレビューし、指摘をエージェントの作業ループへ戻すことを目的とする、とREADMEに記載。ローカルで動作し、既に設定済みのcoding agentを使う構成と説明されている。

## 依存関係

- READMEはGo 1.27.5+を表示している。レビューは利用者が設定済みのcoding agentでローカル実行されると説明されている。

## 実行条件

- Go 1.27.5+の表示あり。README記載の最短手順は、対象Gitリポジトリで`roborev init`を実行してpost-commit hookを設定し、コミット後に`roborev tui`でレビューを表示する。`roborev agent setup`はClaude CodeとCodex向けのagent hook設定手順として掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリで`roborev init`を実行し、コミット後に`roborev tui`でレビューを確認する。ブラウザーUIは`roborev ui`で開く。Claude CodeとCodex向けのagent連携は`roborev agent setup`で設定する。

## 変更履歴

- 2026-12-26: 初回登録

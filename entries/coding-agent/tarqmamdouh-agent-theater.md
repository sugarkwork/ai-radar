---
name: "Agent Theater"
genre: "coding-agent"
url: "https://github.com/tarqmamdouh/agent-theater"
repo: "tarqmamdouh/agent-theater"
license: "unknown"
stars: 565
language: "JavaScript"
created: "2026-11-20"
updated: "2026-11-22"
forks: 38
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 6487
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得情報では不明。公開モードの情報保護やローカル限定動作は作者の説明に基づく。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134469483796246536"]
fetched_at: "2026-12-21T11:53:54.506613+00:00"
---

# Agent Theater

## 出来ること

- 作者の説明では、Claude Codeがローカルに書き込む記録を読み、エージェントの役割や進行状況をピクセルアートで表示する。過去の時間帯のタイムラプスや動画の書き出しにも対応するとしている。

## 目的・背景

- 複数のエージェントによる実装、レビュー、テストなどの進行状況を別画面やエディター内で把握するための可視化ツール。公開モードでは作業内容を一般的な短い表現で表示すると作者は説明している。

## 依存関係

- スタンドアロン版はNode.js 24以上が必要。READMEによれば追加の依存パッケージやビルド工程は不要。Claude Code連携にはClaude Codeを使用する。

## 実行条件

- 作者によればNode.jsサーバーは127.0.0.1で待ち受ける。WindowsとWSLのClaude Codeセッションは分離されるため、対象セッションと同じ環境に導入する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 24以上を用意し、`npx github:tarqmamdouh/agent-theater` を実行する。README記載のローカル画面を開く。セッション検出は `--once` オプションで確認できる。Claude Codeプラグインとして導入する場合は `claude plugin install agent-theater --marketplace tarqmamdouh/agent-theater` を使用する。

## 変更履歴

- 2026-12-22: 初回登録

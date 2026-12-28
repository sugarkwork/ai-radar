---
name: "Multica"
genre: "coding-agent"
url: "https://github.com/multica-ai/multica"
repo: "multica-ai/multica"
license: "unknown"
stars: 62094
language: "Go"
created: "2026-01-13"
updated: "2026-12-28"
forks: 8162
open_issues: 2478
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 544007
archived: false
flags: ["unverified"]
risk_notes: "投稿は「共有ボードでissueをAIに割り当て」と紹介しているが、投稿本文は途中で切れており、追加の主張は確認できない。READMEはsource-availableと説明している一方、ライセンス欄はunknown。利用条件はリポジトリのライセンス資料で別途確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/naka_1717/status/2130633979137028122"]
fetched_at: "2026-12-28T16:53:31.457793+00:00"
---

# Multica

## 出来ること

- Antigravity、Claude Code、Codex、Cursorなどのコーディングエージェントとチームメンバーを共有ワークスペースに接続し、issueをエージェントに割り当てて実行し、コメントや差分をレビューする。READMEには定期実行やwebhookによる作業開始、実行ログの確認、セルフホストの説明もある。これらはREADMEに記載された機能であり、個別環境での動作は未確認。

## 目的・背景

- 複数のエージェントやチームメンバーの作業を一つのワークスペースで管理し、実行内容と差分をissueに関連付けてレビューするためのツール。

## 依存関係

- READMEで具体的な依存ライブラリ一覧は確認できない。エージェント実行には利用するエージェントCLIとランタイムの設定が関係するが、必要な依存関係の全容は不明。

## 実行条件

- READMEは自分のマシンまたはサーバーでのエージェント実行、およびDocker ComposeまたはHelmによるセルフホストに言及している。具体的なOS、最低バージョン、必要資源は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから確認できる範囲では、ワークスペースにエージェントとランタイムを接続し、issueにエージェントを割り当てて実行結果をレビューする。詳細な導入手順はREADME内のQuickstartへの案内を参照。

## 変更履歴

- 2026-12-28: 初回登録

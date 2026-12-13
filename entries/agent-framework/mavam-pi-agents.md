---
name: "pi-agents"
genre: "agent-framework"
url: "https://github.com/mavam/pi-agents"
repo: "mavam/pi-agents"
license: "MIT"
stars: 106
language: "TypeScript"
created: "2026-03-01"
updated: "2026-12-12"
forks: 8
open_issues: 0
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 5912
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明に基づく。実機での動作や実用性は独立検証していない。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/GitTrend0x/status/2121498390328398194"]
fetched_at: "2026-12-13T23:25:59.306005+00:00"
---

# pi-agents

## 出来ること

- Piで名前付きエージェントを起動して作業を委任でき、エージェントはバックグラウンドで動作して最終メッセージを返す。進捗を確認し、会話したり停止したりできる。複数エージェントのグラフ実行やエージェント間のメッセージにも対応するとREADMEは説明している。

## 目的・背景

- Piの会話を続けながら別のエージェントに作業を任せ、結果を受け取るための拡張。READMEはクラッシュや再起動後もエージェントが存続すると説明している。

## 依存関係

- Pi上で動作し、利用者のPiログイン、モデル、MCPサーバー、共有された拡張ツールを利用するとREADMEに記載。詳しい依存条件はREADME抜粋に記載なし。

## 実行条件

- READMEにはPi上で動作することが記載されている。対応OSや必要バージョンなどの実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piで `pi install npm:pi-agents` を実行してインストールする。使用例として、会話中にエージェントへ `Have an agent review src/run for error handling while we keep going.` のように委任を指示する方法がREADMEに示されている。

## 変更履歴

- 2026-12-13: 初回登録

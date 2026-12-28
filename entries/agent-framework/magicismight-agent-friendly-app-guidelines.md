---
name: "Agent-Friendly App Guidelines"
genre: "agent-framework"
url: "https://github.com/magicismight/agent-friendly-app-guidelines"
repo: "magicismight/agent-friendly-app-guidelines"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-26"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 268
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は指針を6項目としているが、対象リポジトリのREADMEはSeven guidelinesとして7項目を列挙している。 独立提案として公開された指針で、READMEから実用性や再現性の独立検証は確認できない。元投稿は指針を6項目としているが、公式READMEは7項目を列挙している。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137152668493566301"]
fetched_at: "2026-12-28T03:11:19.120516+00:00"
---

# Agent-Friendly App Guidelines

## 出来ること

- アプリで人とエージェントが対象オブジェクトと版を特定し、操作を段階的に開示し、変更内容を確認できるreceiptを返し、新しい作業との競合を防ぎ、権限を守り、復旧や設定変更に対応するための指針を示す。READMEにはPython 3で実行するカレンダーCLIの例もある。

## 目的・背景

- 人とエージェントが古い状態をもとに作業して変更を巻き戻す、といった引き継ぎ上の問題を避け、チャット履歴に頼らず互いの作業を確認して引き継げるアプリ設計を目指す。READMEは本プロジェクトを独立した提案と説明している。

## 依存関係

- READMEの例はPython 3を使う。その他の依存関係はREADMEに記載がない。

## 実行条件

- READMEはexamples/からPython 3でカレンダーCLI例を実行するよう案内している。対応OSや追加の実行条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- examples/で `./event --help --json` と `./event agenda --help --json` を実行してヘルプを確認する。続けて `./event agenda planning.json --rev 2 --text "Pick a launch date" -o review.json --json` を実行し、生成されたreview.jsonを開いてagendaの追加と会議日時を確認する。READMEは最初の2コマンドをヘルプ参照、3つ目をreview.json作成とreceipt返却の例として説明している。

## 変更履歴

- 2026-12-28: 初回登録

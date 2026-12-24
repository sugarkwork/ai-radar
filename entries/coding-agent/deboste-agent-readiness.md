---
name: "Atlas Agent Readiness"
genre: "coding-agent"
url: "https://github.com/deboste/agent-readiness"
repo: "deboste/agent-readiness"
stars: 4
forks: 0
open_issues: 1
size_kb: 9409
language: "Python"
created: "2026-12-10"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 43
commits_90d: 43
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136066158105424102"]
fetched_at: "2026-12-24T19:16:05.174825+00:00"
---

# Atlas Agent Readiness

## 出来ること

- リポジトリのエージェント対応度を0〜5で採点し、確認できた証拠と優先して直す項目を示す。Audit、Explain、Plan、Fix、Compareの各モードがあり、HTMLレポート内のシミュレーターでは改善項目を選んで到達レベルを試算できる。READMEによるとシミュレーションはオフラインで動作し、監査結果は変更しない。

## 目的・背景

- CIテストが通っていても、エージェントの実効権限など別の準備項目が不足すると評価レベルが上がらない場合がある、という観点でリポジトリの準備状況を点検する。README記載の作者による自己評価では、2026-12-14に自身のリポジトリをv0.18.0で評価し、総得点率72%でLevel 2/5。Level 3には自身の基準項目の80%が必要で、該当リポジトリは67%、またエージェントの実効権限を検証できなかったとしている。これはREADMEに記載された作者の評価結果であり、独立した実測ではない。

## 依存関係

- Python 3.9以降が必要。READMEではサードパーティ製Pythonパッケージは不要とされている。`npx skills add`で導入する場合はNode.jsも必要。ブランチ保護、CI実行、プルリクエストの確認には、任意で`gh`、`glab`または`az`へのログインを利用できる。PDF出力にはChromiumベースのブラウザーが必要。

## 実行条件

- GitとPython 3.9以降を用意し、評価対象リポジトリから`npx skills add deboste/agent-readiness --skill atlas-agent-readiness`を実行して導入する。対応エージェントをリポジトリで開き、「Is this repo ready for coding agents?」などと依頼して利用する。READMEによると既定ではファイルを読み、レポートと計画を書き出す。プロジェクトコマンドの実行、CI結果の確認、コード変更には利用者の許可が必要で、権限・Hook・MCP・CIの変更は具体的なパッチへの承認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象リポジトリにGitとPython 3.9以降を用意する。`npx`経由で導入する場合はNode.jsも用意する。
2. リポジトリ内で`npx skills add deboste/agent-readiness --skill atlas-agent-readiness`を実行する。
3. 対応するコーディングエージェントで対象リポジトリを開き、「Use Atlas Agent Readiness to audit this repo. What blocks the next level? Show me the evidence.」などと依頼する。
4. `.agent-readiness/`内のレポートで評価レベル、アプリごとの内訳、根拠、未検証項目、次レベルへの計画を確認する。

## 変更履歴

- 2026-12-24: 初回登録

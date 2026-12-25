---
name: "Loop Engineering"
genre: "coding-agent"
url: "https://github.com/cobusgreyling/loop-engineering"
repo: "cobusgreyling/loop-engineering"
stars: 11959
forks: 1591
open_issues: 60
size_kb: 8777
language: "TypeScript"
created: "2026-06-09"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 59
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2133399805347148170"]
fetched_at: "2026-12-25T07:32:07.247130+00:00"
---

# Loop Engineering

## 出来ること

- READMEでは、日次トリアージ、PR監視、CI・依存関係の点検、変更履歴の下書きなどのパターンを提供する。CLIには init、doctor、status、audit、cost がある。Claude Code、Codex、Grok、Opencode、OpenClaw、GitHub Actionsの利用例を掲載している。

## 目的・背景

- 作業の発見、エージェントへの委任、結果の検証、状態の永続化を組み合わせてコードベースを運用するためのパターン集。作者は、検証器が1週間正しく動作してから L1 report、L2 assisted、L3 unattended の順に進めることを推奨している。無人運用の誤りやトークン費用の増大にも注意を促している。

## 依存関係

- READMEの導入例は npm パッケージ @cobusgreyling/loop を npx で呼び出す。Node.jsやnpmの最低バージョン、各ツールの認証条件はREADMEでは確認できない。

## 実行条件

- READMEのCLI例では対象リポジトリのディレクトリで実行する。--tool を省略すると claude が既定値となる。初週はレポート専用の運用を推奨している。対応OSはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象リポジトリで次の順に実行する。

```bash
npx @cobusgreyling/loop init . --pattern daily-triage --tool claude
npx @cobusgreyling/loop doctor .
npx @cobusgreyling/loop cost --pattern daily-triage --level L1
```

Codexを選ぶ場合は --tool codex を指定する。初週はレポート専用で運用し、検証結果を確認する。

## 変更履歴

- 2026-12-25: 初回登録

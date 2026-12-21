---
name: "oh-my-codex (OMX)"
genre: "agent-framework"
url: "https://github.com/Yeachan-Heo/oh-my-codex"
repo: "Yeachan-Heo/oh-my-codex"
license: "MIT"
stars: 33973
language: "TypeScript"
created: "2026-02-02"
updated: "2026-12-21"
forks: 2544
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 43754
archived: false
flags: ["unverified"]
risk_notes: "READMEはmacOS/LinuxとCodex CLIを推奨し、ネイティブWindowsとCodex Appは既定の利用環境ではなく、動作が不安定になる可能性がありサポートも限定的と説明している。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134576540054687844"]
fetched_at: "2026-12-21T03:58:42.291371+00:00"
---

# oh-my-codex (OMX)

## 出来ること

- 公式READMEでは、oh-my-codex (OMX) をOpenAI Codex CLI向けのワークフローレイヤーと説明している。`$plan`、`$ultragoal`、`$team`、`$code-review`、`$ultraqa`を個別に呼び出せ、プロジェクトのガイダンス、計画、ログ、状態を`.omx/`に保持すると記載されている。

## 目的・背景

- Codexを実行エンジンとして使い、作業の明確化から完了までのワークフローを支援することを目的としている。これらはREADMEに記載されたプロジェクトの説明であり、独立した性能評価ではない。

## 依存関係

- READMEはNode.js 20以上と、PATH上で利用でき認証済みの`codex`コマンドを前提としている。Codex CLIをnpmで導入する場合は`@openai/codex`を使う手順も示されている。

## 実行条件

- READMEが推奨する既定環境はmacOSまたはLinuxとCodex CLI。ネイティブWindowsとCodex Appはサポートが限定的で、動作が不安定になる可能性があると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex CLIが既に導入済みなら、対象プロジェクトで`codex --version`を確認し、`npm install -g oh-my-codex`を実行する。Codex CLIが未導入でnpm管理を希望する場合は、`npm install -g @openai/codex`の後に`npm install -g oh-my-codex`を実行する。導入後は利用範囲に応じて`omx setup --scope project --merge-agents`または`omx setup --scope user`を選ぶ。

## 変更履歴

- 2026-12-21: 初回登録

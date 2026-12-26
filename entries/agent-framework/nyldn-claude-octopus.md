---
name: "Claude Octopus"
genre: "agent-framework"
url: "https://github.com/nyldn/claude-octopus"
repo: "nyldn/claude-octopus"
license: "MIT"
stars: 4616
language: "Shell"
created: "2026-01-15"
updated: "2026-12-26"
forks: 428
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 28495
archived: false
flags: ["unverified"]
risk_notes: "複数モデルの合意による品質向上や検出効果はREADME上の説明で、独立した実測としては確認していない。README掲載のベンチマークも自己申告・未検証。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136868909966127398"]
fetched_at: "2026-12-26T18:28:07.460894+00:00"
---

# Claude Octopus

## 出来ること

- Claude Codeをホストに、Codex、Antigravity CLI、Copilot、Qwen、Ollama、Perplexity、OpenRouter、OrcaRouter、OpenCode、Cursor CLI、Grok、Kimi Codeの12外部プロバイダーを統合するとREADMEに記載。`/octo:review`で複数モデルによるコード・PRレビュー、`/octo:council`で複数モデルのパネル討議、`/octo:embrace`で各フェーズにコンセンサスゲートを設けた開発フローを利用できる。

## 目的・背景

- READMEは、単一モデルの見落としに備えて複数モデルの合意や意見の相違を確認する用途を掲げている。効果の説明はプロジェクト作者によるもので、独立検証済みの結果とは区別が必要。

## 依存関係

- READMEのCLI導入手順はNode.js 20以上とGitを指定。Claude Codeプラグインとして導入する方法も掲載されている。外部プロバイダーは開始時に必須ではなく、利用するCLIまたはAPIキーが検出されると有効になるとREADMEに記載。

## 実行条件

- README記載の最低対応ランタイムはClaude Code v2.1.346以上。Linux、macOS、ネイティブWindowsに対応すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code内で ` /plugin install octo@nyldn-plugins ` を実行する方法、またはNode.js 20以上とGitの環境で `npm install -g "github:nyldn/claude-octopus#semver:*" && octopus install --host auto --apply && octopus setup` を実行する方法がREADMEに掲載されている。レビューは `/octo:review --staged`、合議は `/octo:council --goal decision --style adversarial "議題"` から実行できる。

## 変更履歴

- 2026-12-26: 初回登録

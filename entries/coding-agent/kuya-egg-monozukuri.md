---
name: "Monozukuri"
genre: "coding-agent"
url: "https://github.com/kuya-egg/Monozukuri"
repo: "kuya-egg/Monozukuri"
license: "MIT"
stars: 26
language: "unknown"
created: "2026-09-09"
updated: "2026-09-28"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2314
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/lovethelife2333/status/2131601219281969554"]
fetched_at: "2026-12-12T16:38:22.214202+00:00"
---

# Monozukuri

## 出来ること

- Agent Skills一式。タスクを分類しリスクを評価するrouter、greenfield向け4段階blueprint、設計・実装・テスト・レビュー・リリースなどに対応する個別Skillを含む。READMEは、検証や保守性を重視するソフトウェア開発方法論を提供すると説明している。

## 目的・背景

- 使い捨ての出力ではなく、理解・検証・変更しやすい保守可能なソフトウェアを作るための方法論。READMEは日本のものづくりに着想を得た原則を、規範ではなく比喩として扱うと説明している。

## 依存関係

- READMEには個別の実行依存関係の記載なし。導入にはskills CLIまたはClaude Codeプラグインを利用する手順が記載されている。

## 実行条件

- Agent Skills形式に対応するエージェントで利用可能とREADMEに記載。Claude Codeではプラグインとして、Codexでは`$monozukuri-core`として呼び出す例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- skills CLIで中核Skillを導入する場合：`npx skills add kuya-egg/Monozukuri --skill monozukuri-core`。全Skillを導入する場合：`npx skills add kuya-egg/Monozukuri --skill '*'`。Claude Codeでは`/plugin marketplace add kuya-egg/Monozukuri`の後に`/plugin install monozukuri@monozukuri`。

## 変更履歴

- 2026-12-12: 初回登録

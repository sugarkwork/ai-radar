---
name: "Lodestar"
genre: "coding-agent"
url: "https://github.com/chipfighter/lodestar"
repo: "chipfighter/lodestar"
license: "MIT"
stars: 2
language: "TypeScript"
created: "2026-11-22"
updated: "2026-11-29"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 14
size_kb: 2184
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Ryrenz/status/2126588417186140446"]
fetched_at: "2027-01-02T10:05:03.436084+00:00"
---

# Lodestar

## 出来ること

- Claude Codeではセッション開始時にAgent（スキル集合）を選び、セッション中はその集合を使う。サブエージェントごとの集合設定、スキルのカテゴリ分け、Agent作成にも対応するとREADMEに記載。CodexではWindowsトレイクライアントでAgentを作成・選択し、新規セッションに適用する。

## 目的・背景

- READMEでは、インストール済みの全スキルを毎セッションモデルに見せる代わりに、作業に必要なスキルだけをセッション単位で選べるようにするツールと説明されている。

## 依存関係

- Claude Code用プラグイン。Codex連携にはWindowsトレイクライアントが必要。クライアントはTauri、Rust、React、Fluent UI、WebView2を使用するとREADMEに記載。

## 実行条件

- Windows用トレイクライアントは任意。Claude CodeプラグインはClaude Codeのセッションからインストールする。Codex連携はCodexのデスクトップアプリまたはCLIがインストール済みの場合にクライアント上で表示されるとREADMEに記載。日本語の機能対応はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeのセッションで `/plugin install skill-loadout --marketplace chipfighter/lodestar` を実行して導入する。新規セッションの最初のメッセージ後にAgentを選択するか、`/loadout <Agent>` を使う。CodexではWindowsクライアントでCodexを選び、Agentを作成またはコピーして、新規セッション用Agentを選択する。

## 変更履歴

- 2027-01-02: 初回登録

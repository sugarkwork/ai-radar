---
name: "Claude Brain"
genre: "coding-agent"
url: "https://github.com/memvid/claude-brain"
repo: "memvid/claude-brain"
license: "MIT"
stars: 588
language: "TypeScript"
created: "2025-12-18"
updated: "2026-01-19"
forks: 59
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 48218
archived: false
flags: ["unverified"]
risk_notes: "README記載の「100% local」「10K件以上を1ms未満で検索」などの説明は独立検証されていない。READMEでは依存関係や対応OSの詳細は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124702729012654290"]
fetched_at: "2026-12-27T07:30:02.326277+00:00"
---

# Claude Brain

## 出来ること

- Claude Codeのセッション情報、決定事項、バグ、解決策を`.claude/mind.mv2`に保存し、次回セッション開始時に自動挿入するとREADMEは説明している。`/mind search`、`/mind ask`、`/mind stats`、`/mind recent`で検索や参照ができる。

## 目的・背景

- Claude Codeの会話をまたいでプロジェクトの文脈を保持し、過去の決定や対応内容を再利用するためのプラグイン。

## 依存関係

- READMEは保存先を単一の`.mv2`ファイルとし、データベース、クラウド、APIキーは不要と説明している。任意のCLI利用には`memvid-cli`をnpmでインストールする手順がある。

## 実行条件

- Claude Codeのプラグインとして導入する。READMEの手順は`/plugin add marketplace memvid/claude-brain`を実行し、`/plugins`でmindプラグインを有効化して再起動するもの。任意のCLI手順にはnpmが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで`/plugin add marketplace memvid/claude-brain`を実行し、`/plugins`からmindを有効化して再起動する。任意で`npm install -g memvid-cli`を行うと、`memvid stats .claude/mind.mv2`や`memvid find .claude/mind.mv2 "auth"`などのCLIコマンドを使える。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "MDA Open Spec"
genre: "coding-agent"
url: "https://github.com/sno-ai/mda"
flags: ["unverified"]
risk_notes: "対応範囲はREADMEの記述に基づく。SKILL.mdの5環境では作者が検証済みと報告しているが、AGENTS.mdの対応先は別の記述であり、全プラットフォームでの動作は確認できない。署名検証には署名付き成果物が必要。"
repo: "sno-ai/mda"
stars: 618
forks: 31
open_issues: 2
size_kb: 4806
language: "TypeScript"
created: "2025-04-14"
updated: "2026-05-26"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136061973838057488"]
fetched_at: "2026-12-25T00:56:12.652925+00:00"
---

# MDA Open Spec

## 出来ること

- MDAはMarkdownの拡張仕様。`.mda`から`SKILL.md`、`AGENTS.md`、`MCP-SERVER.md`とJSONサイドカー、`CLAUDE.md`を生成する。任意のYAMLメタデータ、型付き脚注による文書間の関係、ダイジェストと署名の情報を扱う。

## 目的・背景

- 同じ指示文を複数の形式で管理した際の内容のずれを減らすための仕様。作者は、依存関係や署名者情報を機械可読な形で記録することも目的に挙げている。

## 依存関係

- READMEではJSON Schema 2020-12による検証、JCS、DSSE、Sigstoreを説明している。CLIのインストール依存パッケージは取得済みREADMEの範囲では不明。

## 実行条件

- READMEではエージェントによる直接作成、人手による直接作成、CLIによるコンパイルの3方式を説明している。OSやランタイムの最低バージョンは取得済みREADMEの範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `name`と`description`を含むMarkdownを`.mda`ファイルとして用意する。2. 必要に応じてMDAメタデータを追加する。3. READMEのパイプラインにある`mda compile`で対象形式を生成する。具体的な引数とインストール手順は取得済みREADMEの範囲では確認できない。

## 変更履歴

- 2026-12-25: 初回登録

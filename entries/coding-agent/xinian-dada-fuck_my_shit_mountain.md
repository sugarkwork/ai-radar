---
name: "Fuck My Shit Mountain"
genre: "coding-agent"
url: "https://github.com/XiNian-dada/Fuck_My_Shit_Mountain"
repo: "XiNian-dada/Fuck_My_Shit_Mountain"
license: "MIT"
language: "Python"
created: "2026-06-03"
updated: "2026-12-13"
forks: 46
open_issues: 0
commit_cadence: "weekly"
size_kb: 4427
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・効果説明は作者による記述で、独立した監査品質や実用性の検証はありません。"
stars: 512
commits_30d: 4
commits_90d: 12
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ruyi3699/status/2126303275612082415"]
fetched_at: "2027-01-01T13:32:32.523595+00:00"
---

# Fuck My Shit Mountain

## 出来ること

- READMEによると、Codex、Claude Code、Copilot、Gemini向けのコード監査Skillです。README記載の監査領域は26以上で、セキュリティ、安定性、性能、テストなどを含みます。発見事項にはコード位置や発生条件、影響、優先度、修正・回帰テストの提案を含める設計とされ、未評価範囲は `Not assessed` と表示します。差分を対象にするincrementalモードがあり、報告はMarkdown、JSON、オフラインHTMLに対応。HTMLはテーマ切替、証拠検索、絞り込み、印刷に対応すると説明されています。これらはREADME上の説明で、監査品質や効果の独立検証を示すものではありません。

## 目的・背景

- READMEは、一般的なAIコードレビューで表面的な指摘や根拠の薄い評価になりうる問題に対し、コード証拠と評価範囲を明示する監査規範として本Skillを説明しています。README自身も、AI監査は人手の詳細レビューや本番環境での実測を完全には代替しないと記載しています。

## 依存関係

- デモJSONからHTMLを生成する手順については、READMEにPython 3標準ライブラリのみで実行できると記載されています。監査Skill本体の実行時依存関係は、提示されたREADME本文では確認できません。

## 実行条件

- READMEには、Codex、Claude Code、GitHub Copilot、Gemini CLI向けの配置先と有効化方法が記載されています。Gemini CLIではワークスペースへのインストール前にtrustが必要とされています。監査対象プロジェクトに必要な実行環境や追加条件は、提示されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内の `fuck-my-shit-mountain/` ディレクトリを、利用するAgentのskillsディレクトリへコピーします。README記載の例では、Codexは `~/.codex/skills/fuck-my-shit-mountain/`、Claude Codeは `~/.claude/skills/fuck-my-shit-mountain/` またはプロジェクト内 `.claude/skills/` に配置し、新しい会話で使うか `/fuck-my-shit-mountain` で起動します。CopilotとGemini CLIの配置先・再読み込み方法もREADMEに記載されています。

## 変更履歴

- 2027-01-01: 初回登録

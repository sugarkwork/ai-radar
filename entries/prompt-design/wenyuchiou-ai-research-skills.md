---
name: "AI Research Skills"
genre: "prompt-design"
url: "https://github.com/WenyuChiou/ai-research-skills"
repo: "WenyuChiou/ai-research-skills"
stars: 756
forks: 55
open_issues: 1
size_kb: 37458
language: "Python"
created: "2026-04-25"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 62
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134612355090715088"]
fetched_at: "2026-12-21T00:14:44.448060+00:00"
---

# AI Research Skills

## 出来ること

- 作者の説明では、文献探索・選別、論文要約、研究設計、分析・図表の検証、論文執筆、査読対応、研究状態の保存を支援する。Zotero管理やCodexへの作業委譲用の技能も収録。

## 目的・背景

- 大学院生、博士研究員、研究支援担当者向けに、18個の技能を8段階の研究工程に整理したカタログ。Research Hubは別のローカルワークスペース。

## 依存関係

- 導入手順ではGitと対応ホストを使用。Claude Code、Codex、Gemini、Antigravity、Cursor向けの案内がある。Research HubとZotero・Obsidian・NotebookLM連携は任意。

## 実行条件

- macOS/Linux/Git Bash向けシェルとWindows PowerShellの導入手順を掲載。Hubの導入にはPython 3.10以上の仮想環境を使用する。自動検出による導入は検出された全ホストが対象。READMEではMITライセンスと表記。静的検査は実ホスト上の動作を保証しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- インストール不要の試用では公開要旨2件をA・BとしてAIに貼り、各主張の出典、矛盾、不確実性、次に読む節を最大3項目で比較させる。Codex用に導入する場合は `git clone --depth 1 https://github.com/WenyuChiou/ai-research-skills.git` を実行し、macOS/Linuxでは `bash ai-research-skills/scripts/deploy.sh --platform codex`、Windowsでは `powershell -ExecutionPolicy Bypass -File .\ai-research-skills\scripts\deploy.ps1 -Platform codex` を使用する。

## 変更履歴

- 2026-12-21: 初回登録

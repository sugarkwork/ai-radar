---
name: "Auto-claude-code-research-in-sleep (ARIS)"
genre: "coding-agent"
url: "https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep"
repo: "wanshuiyin/Auto-claude-code-research-in-sleep"
license: "MIT"
stars: 21585
language: "Python"
created: "2026-03-10"
updated: "2026-12-30"
forks: 1703
open_issues: 90
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 36054
archived: false
flags: ["unverified"]
risk_notes: "README抜粋からは、各ワークフローの完全な実行手順、必要なアカウント・API条件、全依存関係を確認できない。自動実験やレビューの実用性・再現性は独立検証していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138236307578957960"]
fetched_at: "2026-12-31T18:40:58.622635+00:00"
---

# Auto-claude-code-research-in-sleep (ARIS)

## 出来ること

- READMEはARISを、研究ワークフローをMarkdownの`SKILL.md`として提供する方法論と説明している。研究方向の検討、論文の評価・弱点の特定、実験、論述の見直しを扱うと記載。Claude Code、Codex CLI、Cursor、Trae、Antigravity、GitHub Copilot CLI、Pi、OpenClawなどで使う案内がある。READMEの説明する機能であり、独立した動作検証ではない。

## 目的・背景

- READMEは、実行役と独立したレビュー役を組み合わせることで、実行役が見落とした弱点を見つける設計意図を説明している。クロスモデルレビューは既定で2モデルとし、Codex MCPを既定のレビュー役として記載。効果に関する説明は作者による主張で、独立実測の結果としては確認していない。

## 依存関係

- READMEはスキル層について「No database, no Docker」と説明し、Claude Code、Codex CLIなど複数の実行環境への適応資料を案内している。利用するモデルやAPIの具体的な必須条件、各環境の依存関係はこのREADME抜粋から確認できない。

## 実行条件

- READMEは、研究方向から始める例として`/research-pipeline "factorized gap in discrete diffusion LMs"`を掲載し、既定では`NARRATIVE_REPORT.md`で停止し、`AUTO_WRITE=false`と説明している。W3まで進める場合は`auto_write: true`とvenueを指定する例がある。実行環境ごとの完全な設定やAPI要件は抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに掲載された例では、利用環境で`/research-pipeline "factorized gap in discrete diffusion LMs"`を実行して研究方向の検討を開始する。既定では`NARRATIVE_REPORT.md`まで進み、W3へ続ける設定例は`auto_write: true, venue: NeurIPS`。これはREADMEに記載された手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-31: 初回登録

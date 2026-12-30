---
name: "cc-skills"
genre: "coding-agent"
url: "https://github.com/samber/cc-skills"
flags: ["unverified"]
risk_notes: "frontend-design-deslopの個別ファイルは未確認。対応OSや各クライアントの必要バージョンはREADMEの取得部分では不明。"
repo: "samber/cc-skills"
stars: 394
forks: 30
open_issues: 6
size_kb: 1300
language: "CSS"
created: "2026-03-21"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RoundtableSpace/status/2125767746881486920"]
fetched_at: "2026-12-30T01:28:17.013083+00:00"
---

# cc-skills

## 出来ること

- マーケティングやエンジニアリング向けの再利用可能なAIエージェント用スキル集。READMEによると、frontend-design-deslopは、ブランドの方向性からタイポグラフィ、配色、コンポーネントの状態、余白、モーションなどを検討し、DESIGN.mdのデザイントークン契約を作る。デザイン改善の効果は独立検証していない。

## 目的・背景

- READMEは、専門領域の指示を必要時に読み込むことで、コンテキストを膨らませずにアシスタントを拡張するものと説明している。スキル間で規約を参照する場合があり、一部だけの導入では指針が不完全になる可能性がある。

## 依存関係

- READMEは、Agent Skills互換ツール向けのskills CLIによる導入を案内している。Claude Code、Gemini CLI、Codexなど、クライアント別の導入手順も掲載している。

## 実行条件

- 利用するAIエージェントと、そのクライアントに応じたスキルの導入環境が必要。対応OSや必要バージョンは取得済みREADMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法では、Agent Skills互換ツール向けに `npx skills add https://github.com/samber/cc-skills --all` で全スキルを導入する。個別導入にはREADMEの `--skill` オプションを参照する。実行・動作確認は行っていない。

## 変更履歴

- 2026-12-30: 初回登録

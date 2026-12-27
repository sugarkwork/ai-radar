---
name: "Ryze AI SEO Claude Skills for Google Search Console"
genre: "coding-agent"
url: "https://github.com/Ryze-AI-Adgent/seo-skills"
repo: "Ryze-AI-Adgent/seo-skills"
license: "MIT"
stars: 280
language: "Python"
created: "2026-12-03"
updated: "2026-12-03"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 587
archived: false
flags: ["unverified"]
risk_notes: "Search Consoleのレポートをエクスポートして使う方法と、Ryze接続でデータを取得する方法がある。投稿文だけではこの利用条件の違いが分からないため、READMEに沿って記載した。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2132075687397728398"]
fetched_at: "2026-12-27T02:36:03.656162+00:00"
---

# Ryze AI SEO Claude Skills for Google Search Console

## 出来ること

- Search Consoleのエクスポートを使ったSEO監査、クリック減少の調査、インデックス状況の確認、キーワード調査を行うClaude Skills。READMEでは、クリック減少ページやクエリ、インデックス上の問題、改善候補などを調べる用途が挙げられている。Ryze接続時はSearch Consoleレポートの取得にも対応すると説明されている。

## 目的・背景

- Search Consoleのデータを基にSEO上の問題や確認候補を整理し、優先度を付けた対応案を得るためのSkills。READMEは、Search Consoleのデータに欠落行があり得ることや、追加クリック数の推定がサイトのクリック率に基づくことも説明している。

## 依存関係

- Claude Codeではプラグインまたは`npx skills add`で導入する。Claude.aiまたはClaude Desktopでは、`skills/`内の各SkillフォルダーをZIP化してアップロードし、コード実行を有効にする手順が記載されている。入力データとしてSearch Consoleのエクスポートを利用できる。接続済みSearch Consoleからの取得にはRyze接続が必要。

## 実行条件

- READMEに記載された対応環境はClaude Code、Claude.ai、Claude Desktop。各監査で必要なエクスポートはタスクごとに異なり、SEO監査では直近3か月と前期間のPerformance比較およびPage indexing、流入減少調査では最大16か月の日次クリックデータなどを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeのプロンプトで`/plugin marketplace add Ryze-AI-Adgent/ryze-ai-agent-seo-skills`、続けて`/plugin install seo-search-console@seo-skills`を実行する。導入後、「Audit my site's SEO. What should I export?」と尋ねると、READMEの説明では必要なエクスポートを案内する。Claude.aiまたはDesktopでは、対象Skillのフォルダーを`<skill>/SKILL.md`を含むZIPにして、Customize → Skills → + → Create skill → Upload a skillから登録する。

## 変更履歴

- 2026-12-27: 初回登録

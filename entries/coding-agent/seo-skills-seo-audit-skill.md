---
name: "SEOmator SEO Audit Tool & Skill"
genre: "coding-agent"
url: "https://github.com/seo-skills/seo-audit-skill"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は実際のGSCデータを使うと述べているが、READMEではSearch Consoleデータは監査に含まれないとしている。 投稿は実際のGSCデータを使うと述べていますが、READMEは「Search Console data is not part of the audit yet」と説明しています。投稿にあるCloudflareトークンの利用と5つのSkillについては、確認できたREADME範囲では裏付けを確認できません。投稿の月間ダウンロード数とLLM出力のトークン削減率も独立確認できていません。"
repo: "seo-skills/seo-audit-skill"
stars: 1279
forks: 138
open_issues: 1
size_kb: 11461
language: "TypeScript"
created: "2026-01-23"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 26
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TiagerBao/status/2135153501886153212"]
fetched_at: "2026-12-22T05:12:21.616318+00:00"
---

# SEOmator SEO Audit Tool & Skill

## 出来ること

- 公式READMEによると、CLI、Electronデスクトップアプリ、Claude Code Skillとして提供され、398ルール・20カテゴリでSEO監査を行う。出力形式はConsole、JSON、HTML、Markdown、LLM向けXML。Core Web Vitalsの測定にはPlaywrightを使う。監査履歴はローカルSQLiteに保存され、CIゲートや設定ファイルにも対応すると説明されている。

## 目的・背景

- 公式READMEは、サイトを監査して優先順位付きの修正可能なレポートを返すツールと説明している。監査では測定できなかった項目を未測定として示す方針も記載されている。検索トラフィックデータの取得は対象外で、Search Consoleデータは監査に含まれないと明記されている。

## 依存関係

- READMEのnpm導入例では、npmで`@seomator/seo-audit`をグローバルインストールする。Core Web Vitals測定時はシステムのChrome、Chromium、またはEdgeを自動利用すると説明されている。

## 実行条件

- README記載のCLI導入例は`npm install -g @seomator/seo-audit`の後、`seomator audit https://example.com`を実行する。ソースから実行する場合は`npm install`、`npm run build`の後、`./dist/cli.js audit https://example.com`を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのnpm導入手順に従い、`npm install -g @seomator/seo-audit`を実行してから、`seomator audit https://example.com`で監査する。

## 変更履歴

- 2026-12-22: 初回登録

---
name: "SEO Skills for Claude Code, Cursor, Codex & AI Agents"
genre: "agent-framework"
url: "https://github.com/Illyism/seo-skills"
flags: ["unverified"]
risk_notes: "READMEが説明するPR生成や検索順位・AI検索での引用への効果は独立検証していない。外部SEOサービスを使う場合の料金・利用条件は添付READMEから確定できない。"
repo: "Illyism/seo-skills"
stars: 2695
forks: 282
open_issues: 3
size_kb: 1937
language: "unknown"
created: "2026-06-10"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 34
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/stretchcloud/status/2136213577170096581"]
fetched_at: "2026-12-25T08:37:26.439428+00:00"
---

# SEO Skills for Claude Code, Cursor, Codex & AI Agents

## 出来ること

- 32種類のSKILL.mdを使い、技術SEO監査、Search Console分析、キーワード調査、内部リンク改善、競合比較ページ作成、コンテンツ更新などの作業をエージェントに指示できる。READMEでは修正差分やPRを成果物として説明している。

## 目的・背景

- SEO調査からリポジトリ内の修正までを反復可能な手順にまとめたスキル集。Google検索向けのSEOに加え、AI検索での引用調査を扱うと作者は説明している。

## 依存関係

- 各スキルはAgent Skills仕様に沿ったMarkdownファイル。READMEではnpx skillsまたはClaude Codeのプラグイン機能による導入を案内している。Ahrefs、DataForSEO、Google Search Console関連のスキルには外部サービスとの接続を使う手順がある。

## 実行条件

- READMEはClaude Code、Cursor、Codex、Antigravity、OpenCode、Windsurfなどを導入先として挙げている。Claude Codeのネイティブプラグイン導入は2.1.275以降と記載。ChatGPTやClaude.ai向けにはMarkdownの貼り付けを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、対象プロジェクトで `npx skills add Illyism/seo-skills --skill seo-autopilot` を実行して個別スキルを導入する。全スキルを導入する場合は `npx skills add Illyism/seo-skills` を使う。導入前の一覧確認には `npx skills add Illyism/seo-skills --list` を使える。

## 変更履歴

- 2026-12-25: 初回登録

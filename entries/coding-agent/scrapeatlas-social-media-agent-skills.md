---
name: "Social Media Agent Skills"
genre: "coding-agent"
url: "https://github.com/ScrapeAtlas/social-media-agent-skills"
repo: "ScrapeAtlas/social-media-agent-skills"
license: "MIT"
stars: 141
language: "Python"
created: "2026-11-04"
updated: "2026-12-05"
forks: 6
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 9
size_kb: 153
archived: false
flags: ["unverified"]
risk_notes: "READMEでは新規アカウントに無料クレジットがあると説明されているが、付与量・利用上限・継続条件は記載されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_made_by_joy/status/2131743126834307248"]
fetched_at: "2026-12-27T11:13:17.228474+00:00"
---

# Social Media Agent Skills

## 出来ること

- 投稿の伸び方の調査、コメント分析、動画文字起こしの分析、フック収集、競合投稿・広告の調査、トレンド調査、インフルエンサー候補探し、商品需要調査などのSNSリサーチ用スキルがREADMEに列挙されている。各スキルは調査の流れと、根拠リンク付きのレポート作成を案内するものと説明されている。

## 目的・背景

- AIエージェントにSNSや関連プラットフォームの公開データを調査させ、出典付きのレポートを作るためのワークフローを提供する。READMEはデータ取得元としてTikTok、Instagram、YouTube、X、Redditなどを挙げている。

## 依存関係

- READMEの導入例では`npx skills add ScrapeAtlas/social-media-agent-skills`でスキルを追加し、ScrapeAtlasへの接続が必要。Claude CodeではMCPサーバーへの接続とログイン、CodexではMCP接続とログインを案内している。

## 実行条件

- READMEはClaude Code、Codex、Cursor、Gemini CLIなど、`SKILL.md`を読むエージェントを対象としている。MCPを使わない環境向けにはCLI導入用スキルも案内されている。アカウント作成が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add ScrapeAtlas/social-media-agent-skills`を実行する。2. 利用するエージェントに応じてScrapeAtlas MCPを接続し、README記載の手順でログインする。3. 調査したい内容に合うスキルを選んで依頼する。

## 変更履歴

- 2026-12-27: 初回登録

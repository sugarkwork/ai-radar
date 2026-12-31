---
name: "make-disney-animation"
genre: "coding-agent"
url: "https://github.com/MarcelinoBudiman/make-disney-animation"
repo: "MarcelinoBudiman/make-disney-animation"
license: "MIT"
stars: 31
language: "HTML"
created: "2026-12-28"
updated: "2026-12-29"
forks: 3
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 10273
archived: false
flags: ["unverified"]
risk_notes: "READMEの制作効果や品質評価は作者の説明。記載された手順の実用性・再現性や出力品質は独立確認されていない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/CY160909/status/2137849513704398982"]
fetched_at: "2026-12-31T21:34:42.205707+00:00"
---

# make-disney-animation

## 出来ること

- BlenderとRemotionを使ったプロシージャルな3D/2Dアニメーション制作のためのAgent Skill。READMEは、Disneyの12原則に沿った動き、PBRルック開発、ボリューム照明とコンポジター、効果音の多層構成、静止画での確認後に動画をレンダリングする工程を案内している。

## 目的・背景

- AIコーディングエージェントが作るアニメーションの動きや画作り、音響を改善するための制作手順を提供する。高品質化などの効果はREADMEにおける作者の説明で、独立した品質評価ではない。

## 依存関係

- READMEではBlenderとRemotionを使う制作フローを案内している。導入にはskills CLI（例として`npx skills add`）または手動コピーの方法が記載されている。

## 実行条件

- READMEはClaude Code、Codex、Cursor、Antigravity、OpenClaw向けのskills CLI導入例と、Gemini CLI等を含む手動配置先を示す。個別バージョンやOS要件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI導入例は`npx skills add MarcelinoBudiman/make-disney-animation`。手動導入では、リポジトリの`SKILL.md`をAgentのskillsディレクトリに配置する。制作工程では候補モデルのプレビューと主要静止画を先にレンダリングして確認し、その後にRemotionで合成する動画のレンダリングへ進む。

## 変更履歴

- 2026-12-31: 初回登録

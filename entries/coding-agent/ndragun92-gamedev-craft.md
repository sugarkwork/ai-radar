---
name: "GameDev Craft"
genre: "coding-agent"
url: "https://github.com/ndragun92/gamedev-craft"
repo: "ndragun92/gamedev-craft"
license: "MIT"
stars: 113
language: "Python"
created: "2026-12-17"
updated: "2026-12-18"
forks: 11
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 2701
archived: false
flags: ["unverified"]
risk_notes: "手順と機能説明はREADMEに基づく。インストールや各Skillの実用性・再現性は独立に確認していない。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/nemanjadragun/status/2133675328417763516"]
fetched_at: "2026-12-18T13:17:51.146421+00:00"
---

# GameDev Craft

## 出来ること

- READMEは、CodexとClaude Code向けの19個のAgent Skillsと、2つのブラウザーゲーム制作から得た60 lessonsを掲載している。ゲームの試作計画、問題の調査、変更のレビューなどにSkillを使う方法と、60個のレビュー質問をエージェントなしで使う方法を紹介している。

## 目的・背景

- READMEによると、ゲーム全体の監査やマイルストーンの調整、操作・移動・レベル設計・音声・性能など個別テーマの検討に使う。著者は2つのブラウザーゲーム制作で学んだ内容をまとめたものと説明している。

## 依存関係

- 通常の利用は、リポジトリから使いたいSkillのフォルダーをゲームプロジェクト内のCodexまたはClaude Code向け配置先へコピーする手順。任意のローカルインストーラーはPython標準ライブラリを使用し、ネットワーク要求を行わずSkillのMarkdownのみをコピーするとREADMEに記載されている。

## 実行条件

- 任意のローカルインストーラーの実行にはPython 3.12以降が必要。READMEはWindowsでは `py -3.12` を `python` の代わりに使えるとしている。Skillの利用には、対象クライアントがプロジェクトSkillに対応していることが条件として記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、リポジトリをダウンロードまたはcloneし、使うSkillの指示を確認して、Skillフォルダー全体をゲームプロジェクト内の適切な配置先へコピーする。例として、Codexでは `.agents/skills/gamedev-craft-audit/`、Claude Codeでは `.claude/skills/gamedev-craft-audit/` を挙げている。任意のインストーラーを使う場合はGameDev Craftディレクトリで `python tools/install.py --agent codex --project "../my-game" --dry-run gamedev-craft-audit` を実行し、確認後に `--dry-run` を外して実行する例がある。Claude Code向けには `--agent claude` の例も掲載されている。

## 変更履歴

- 2026-12-18: 初回登録

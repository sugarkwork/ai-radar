---
name: "Agent Video Editing Skills"
genre: "coding-agent"
url: "https://github.com/iamaanahmad/agents-video-editing-skills"
repo: "iamaanahmad/agents-video-editing-skills"
license: "MIT"
stars: 59
language: "Python"
created: "2026-11-11"
updated: "2026-12-17"
forks: 20
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 6
size_kb: 94
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるGPT-6.3 Astraの動画理解能力や、参照動画の分析・再構築がこのリポジトリで実現できることは、READMEから確認できません。投稿内の個別の機能説明はこのリポジトリの確認済み仕様として扱わないでください。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_made_by_joy/status/2131753438178599232"]
fetched_at: "2026-12-27T10:07:45.581555+00:00"
---

# Agent Video Editing Skills

## 出来ること

- AIコーディングエージェント向けに、動画制作・編集のスキルと手順を提供します。READMEにはFFmpeg、HyperFrames、Remotion、Manim、Motion Canvas、Blender、Three.js、ComfyUI/Wan、字幕、音声制作、書き出し、品質確認などが挙げられています。

## 目的・背景

- 複数のエージェントで共通利用できる動画編集スキル集として構成されています。スキルは標準形式の`SKILL.md`フォルダで、エージェントごとの配置先へインストールする設計です。

## 依存関係

- クローンからのインストールにはPython 3.9以上（標準ライブラリのみ）、npx経由のインストールにはNode.js 18.3以上が必要とREADMEに記載されています。個別スキルはFFmpegを使い、一部でNode.jsまたはPythonパッケージを使います。

## 実行条件

- Claude Code、Codex、Kiro、GitHub Copilot、Antigravity、Windsurf、Cursor、Gemini CLI、Cline、OpenCode、Zedなどの配置先をREADMEが案内しています。必要なツールはスキルごとに異なります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 18.3以上の環境では、README記載の例として`npx agents-video-editing-skills --agent claude,kiro,codex --rules`で現在のプロジェクトへインストールできます。クローンから使う場合は、`python scripts/install.py --agent claude,kiro,codex --rules --project /path/to/your/project`を実行します。

## 変更履歴

- 2026-12-27: 初回登録

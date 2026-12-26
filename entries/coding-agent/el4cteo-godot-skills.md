---
name: "Godot Agent Skills"
genre: "coding-agent"
url: "https://github.com/EL4CTEO/godot-skills"
repo: "EL4CTEO/godot-skills"
license: "MIT"
stars: 106
language: "Python"
created: "2026-11-19"
updated: "2026-12-12"
forks: 8
open_issues: 1
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 17
size_kb: 479
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2123781058621833369"]
fetched_at: "2026-12-26T02:22:07.505463+00:00"
---

# Godot Agent Skills

## 出来ること

- Godot 4.8向けに、GDScriptとC#/.NETの開発、2D・3D、物理、UI、アニメーション、シェーダー、音声、ネットワーク、性能、エクスポート、テスト、ナビゲーションAIなどを扱う23個のスキルを提供する。READMEによると、導入したエージェントはインストール済みエンジンのAPIを参照し、Godotを通じたシーン編集やコンパイル・テスト・エクスポート実行による確認を行う。

## 目的・背景

- AIコーディングエージェントがGodot開発を支援するためのスキル集。READMEはGodot 4.8を対象とし、コード例はテストスイートでGodot 4.8上のコンパイル確認を行うと説明している。

## 依存関係

- Godot 4.8（standardまたは.NET）とPython 3.9以降が必要。C#利用時は.NET 10 SDKが必要。Godotを自動検出できない場合はGODOT_EXEを設定する。

## 実行条件

- Claude Code/Codex向けプラグイン導入、npm経由のnpx導入、またはリポジトリをcloneしてmacOS/Linux用install.shかWindows用install.ps1を実行する方法がREADMEに記載されている。対応エージェントはClaude Code、Codex、OpenCode、Gemini CLI、Copilot、Cursor。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 任意の対応エージェントで `npx @el4cteo/godot-skills` を実行する。clone方式ではリポジトリを取得し、macOS/Linuxは `./godot-skills/install/install.sh`、Windowsは `.\godot-skills\install\install.ps1` を実行する。

## 変更履歴

- 2026-12-26: 初回登録

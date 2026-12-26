---
name: "Deterministic Pixel Art"
genre: "coding-agent"
url: "https://github.com/Chenamel/deterministic-pixel-art"
repo: "Chenamel/deterministic-pixel-art"
license: "MIT"
stars: 17
language: "Python"
created: "2026-10-20"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 5210
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2132453055886995549"]
fetched_at: "2026-12-26T16:51:04.631660+00:00"
---

# Deterministic Pixel Art

## 出来ること

- READMEによると、AIエージェントからMCPツールまたはSkill/CLIを使い、ピクセルアートの生成、指定領域の編集、inspect、Aseprite形式への書き出しができる。MCPのクイックスタートでは`render_pixel_art`、`patch_pixel_art`、`export_aseprite`、`inspect_pixel_art`の4ツールを案内。PNGと編集用のJSONソースデータを併用する例、Godot `.tres`向けのオートタイル生成も紹介されている。README記載の機能説明であり、ここでは独立した実機検証をしていない。

## 目的・背景

- READMEは、エージェントとの対話でゲーム用ピクセルアートを作成・部分修正し、プロジェクト内に利用可能なファイルとして出力する用途を掲げる。別GUIを使わず、Asepriteをインストールせずに`.aseprite`を書き出せるとも説明している。

## 依存関係

- READMEのローカルCLI手順ではPython 3.10以上とPillow `>=10.4,<13`を指定し、`requirements.txt`からインストールする。MCP手順は`uvx`からGitHubリポジトリを指定する。README記載の条件。

## 実行条件

- READMEではClaude Code、Cursor、Codex、Windsurf向けのMCP設定例と、Claude Code Plugin、Skill、CLIなどの導入経路を案内している。ローカルCLI例はリポジトリをcloneし、仮想環境を作成して依存関係を入れ、`src/pixel_art.py render`を実行する手順。対応OSの明示は提示されたREADME範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのMCPクイックスタートにある設定例で、`command`を`uvx`、`args`を`["--from", "git+https://github.com/Chenamel/deterministic-pixel-art.git", "dpa-mcp"]`としてMCPサーバーを登録する。CLIの場合はPython 3.10以上と指定範囲のPillowを用意し、README掲載の`python -B src/pixel_art.py render --spec examples/gem-16.json --out output/gem.png --preview output/gem-preview.png --compact`を実行する。

## 変更履歴

- 2026-12-26: 初回登録

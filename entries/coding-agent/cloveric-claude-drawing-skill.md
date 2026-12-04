---
name: "Claude Drawing"
genre: "coding-agent"
url: "https://github.com/cloveric/claude-drawing-skill"
repo: "cloveric/claude-drawing-skill"
license: "MIT"
stars: 445
language: "Python"
created: "2026-09-26"
updated: "2026-11-08"
forks: 47
open_issues: 1
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 45
size_kb: 173445
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120101662543245548"]
fetched_at: "2026-11-28T10:17:17.560166+00:00"
---

# Claude Drawing

## 出来ること

- Claude Code skill と小規模なPython描画ライブラリを提供する。READMEは83種類の画風を挙げ、numpy と Pillow を使ってCPU上でコードから画像を描くとしている。描画の各段階を保存し、GIFにする例もある。

## 目的・背景

- 画像生成モデルを使わず、コードで構図を制御して描画する方式として紹介されている。READMEでは同一シードで同じ絵を描けること、オフライン・CPUで動作することを説明している。これらはREADME記載の説明で、独立した実測ではない。

## 依存関係

- README記載のPython依存パッケージは numpy と Pillow。タイトル文字の描画にはCJKフォントが必要で、システムフォントの自動検出または INKPAINT_FONT での指定方法が案内されている。

## 実行条件

- Claude Code skillとして使う場合は、リポジトリを ~/.claude/skills/claude-drawing に配置し、requirements.txt の依存をインストールする。Pythonの例はリポジトリ内で python3 examples/moon_river.py out.png --stages stages/ のように実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリを ~/.claude/skills/claude-drawing にcloneし、pip install -r ~/.claude/skills/claude-drawing/requirements.txt を実行する。Claudeに「claude绘图」「你自己画」「用代码画」と依頼するか、例として python3 examples/moon_river.py out.png --stages stages/ を実行する。

## 変更履歴

- 2026-12-04: 初回登録

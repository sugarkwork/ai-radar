---
name: "Manim Skill"
genre: "coding-agent"
url: "https://github.com/Yusuke710/manim-skill"
repo: "Yusuke710/manim-skill"
license: "MIT"
stars: 254
language: "HTML"
created: "2026-01-14"
updated: "2026-10-07"
forks: 30
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2285
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2132446548768198697"]
fetched_at: "2026-12-26T17:37:17.228045+00:00"
---

# Manim Skill

## 出来ること

- コーディングエージェントに動画の内容を伝え、Manimコードを生成して動画を作成する。READMEでは、ナレーション、ローカルKokoro TTS、字幕タイミングの確認、レンダリング、音声と映像のmuxを含む流れを説明。無音動画ではナレーションを省略できる。動画ビューアーで時刻・シーン名付きの修正メモを作り、参照フレームを使って修正する手順もある。

## 目的・背景

- Claude CodeまたはCodexを使い、コードを書くように動画を制作・反復修正するためのスキル。READMEは3Blue1Brown風の動画制作を用途として掲げている。

## 依存関係

- README記載の導入手順はuv syncでpyproject.toml由来のPython依存関係（ManimとKokoro音声合成）を導入する。macOSの例ではCairo、pkg-config、FFmpeg、TeX/MathTexの文字描画用にMacTeXもインストールする。

## 実行条件

- READMEにはClaude CodeとCodexで利用できるとある。macOS向けのシステムライブラリ導入例が記載されている。Kokoro TTSはローカル実行でAPIキー不要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneしてディレクトリに移動。2. READMEのmacOS例に従ってCairo、pkg-config、FFmpeg、MacTeXを導入。3. `uv sync`を実行。4. `skills/manim-skill`をClaude CodeまたはCodexのskillsディレクトリへsymlinkする。5. エージェントに動画の内容を伝えて生成し、ビューアーのNotesに修正点を記録して反復する。

## 変更履歴

- 2026-12-26: 初回登録

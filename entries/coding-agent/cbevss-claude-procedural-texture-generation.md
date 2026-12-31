---
name: "Procedural Texture Generation"
genre: "coding-agent"
url: "https://github.com/cbevss/claude-procedural-texture-generation"
repo: "cbevss/claude-procedural-texture-generation"
stars: 0
forks: 1
open_issues: 0
size_kb: 1471
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/BeyondTheBoxCN/status/2138507946187276372"]
fetched_at: "2026-12-31T08:32:26.835567+00:00"
---

# Procedural Texture Generation

## 出来ること

- コードからタイル可能なPBRテクスチャセットを生成し、ベースカラー、ノーマル、ラフネス、メタリック、AO、高さ、ORM、測定範囲入りマニフェストを出力する。ノイズ生成、継ぎ目検査、Blenderプロシージャルの画像ベイクとCyclesベイクとの照合用スクリプトも含む。READMEにはWindows 11、Python 3.13.14、NumPy 2.5.5、Pillow 13.0.0、Blender 5.3.1でのテスト結果が記載されているが、これはリポジトリ作者の報告。

## 目的・背景

- 特定の物理スケールの革・コンクリート・金属などを作る、タイル時に線が出る問題を調べる、ノーマルマップの向きを調整する、Blenderノード素材を画像として書き出す用途をREADMEが挙げている。写真や第三者テクスチャを使わない生成方式と説明されている。

## 依存関係

- スキルの利用にはClaude Codeが必要。README記載のインストールコマンドを使う場合、skills CLIのためNode.js 22.20以降が必要。スクリプト実行にはPython 3.10以降とNumPyが必要。プレビュー生成とテストにはPillow、ベイクとレンダリングにはBlenderが必要。

## 実行条件

- READMEではPython 3.13、NumPy 2.5.5、Windows 11、およびBlender 5.3.1のCycles CPUをテスト済みとしている。Blender 4.2 LTS〜5.2、Linux、macOSは概念上の互換性として記載。GPUベイクや他OS、Three.js・Unity・Godot・Unrealへの読み込みは未テストとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude CodeとNode.js 22.20以降がある場合、プロジェクトルートで `npx skills add cbevss/claude-procedural-texture-generation --agent claude-code --yes` を実行し、新しいClaude Codeセッションを開始するか `/reload-skills` を実行して、`/procedural-texture-generation` を呼び出す。例として、READMEは `python scripts/make_texture_set.py templates/presets/cracked-mud.json --size 1024 --out mud/` によるテクスチャセット出力を示す。

## 変更履歴

- 2026-12-31: 初回登録

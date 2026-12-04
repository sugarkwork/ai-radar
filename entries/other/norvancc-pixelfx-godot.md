---
name: "PixelFX for Godot"
genre: "other"
url: "https://github.com/norvancc/pixelfx-godot"
repo: "norvancc/pixelfx-godot"
license: "MIT"
stars: 30
language: "GDScript"
created: "2026-11-05"
updated: "2026-11-10"
forks: 4
open_issues: 3
commits_30d: 36
commit_cadence: "daily"
commits_90d: 36
size_kb: 140674
archived: false
flags: ["unverified"]
risk_notes: "mainには244アルゴリズムがあるが、READMEによると完全受け入れ済みは52件で、最新リリース0.2.0に含まれるのは5件。未リリースの追加分には未受け入れのものがある。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2126662398035599866"]
fetched_at: "2026-11-28T23:39:06.586401+00:00"
---

# PixelFX for Godot

## 出来ること

- Godot上でGDScriptによりピクセルエフェクトを生成し、`PixelFXPlayer2D`で再生・一時停止・再開・シーク（解析型エフェクト）などを扱える。プリセット、パラメーター上書き、エディター内プレビュー、任意のキャッシュや事前生成にも対応するとREADMEに記載。CPUでピクセルを生成してテクスチャをGodotへ渡す方式。

## 目的・背景

- patch-gg/pixelfxを基にした非公式Godot移植。READMEではmainに244アルゴリズムと245プリセットがある一方、完全受け入れ済みは52アルゴリズム、最新リリース0.2.0に収録されているのは5エフェクトと説明している。

## 依存関係

- READMEによると、実行時にC#、GDExtension、Autoload、Node.js、外部テクスチャは不要。

## 実行条件

- 対象はGodot 4.3以降。README記載のローカル受け入れ環境はGodot 4.7.2 / macOS / GL Compatibility。Godot 4.3 / Ubuntuのヘッドレスチェックも記載されているが、他のバージョンやプラットフォームは自動的にカバーされない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 5つのリリース済みエフェクトを使う場合はReleasesから`pixelfx-addon-0.2.0.zip`を入手。全244アルゴリズムを使う場合はリポジトリのmainを取得し、`addons/pixelfx`をプロジェクトの`addons`へコピーする。Godotで`PixelFXPlayer2D`を追加し、`addons/pixelfx/presets/fireball.tres`をEffectに割り当てる。エディタープレビューは任意でProject Settings → Pluginsから有効化する。

## 変更履歴

- 2026-12-04: 初回登録

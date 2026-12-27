---
name: "Hero skills for Claude Code"
genre: "3d-motion"
url: "https://github.com/kenneth705/hero-skills"
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録。記載された品質評価や制作上の効果は独立に検証していない。作者は実プロジェクト由来の作業メモであり、完成品ではなく、数値や教訓は個別素材に合わせて調整するよう説明している。"
repo: "kenneth705/hero-skills"
stars: 16
forks: 3
open_issues: 0
size_kb: 3508
language: "Python"
created: "2026-12-07"
updated: "2026-12-10"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2131960451147993422"]
fetched_at: "2026-12-27T04:55:52.128721+00:00"
---

# Hero skills for Claude Code

## 出来ること

- READMEによると、`anymachine-hero`はAnyMachine方式を拡張し、形状・厚み・ベベル・画面サイズに応じたセグメント数などの品質ゲートを設け、クレイレンダーの確認後にテクスチャ工程へ進む手順を扱う。ゲーム用メッシュ、リトポロジー、ベイク、4Kテクスチャ上限にも触れ、形状監査・クレイレンダー・bmesh用のスクリプト類を含む。`hero-target-loop`はBlenderをMCP経由で操作し、別のレビュアーエージェントがパーツごとに評価して改訂する反復手順を扱う。レビュー基準テンプレート、事例、コンタクトシート等のスクリプトも含む。

## 目的・背景

- クローズアップに耐える機械・乗り物のアセットをスクリプトで制作するためのスキル集。READMEでは、未発表ゲーム向けSlab motorcycleなど実プロジェクトの作業メモをまとめたものと説明している。

## 依存関係

- README記載の依存先はClaude Code、Blender、Blender MCPアドオン、AnyMachine。テクスチャ工程には別リポジトリのAnyPainterにある`anypainter-texturing`を参照する。画像・カメラスクリプトにはPythonとPillow、numpy、scipyが必要。画像モデルで参照画像を生成する場合はfal APIキーが任意で必要。

## 実行条件

- スキルフォルダを`~/.claude/skills/`またはプロジェクト内の`.claude/skills/`へコピーし、Claude Codeの次のセッションから利用する。READMEの作業メモはBlender 5.2を前提に記述。Blender MCPアドオンを有効にし、`mcpcall.py`にはMCPサーバー側venvのPython `mcp`パッケージが必要。Pythonスクリプトにはプロジェクトvenvの使用を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `.claude/skills/`内の2つのスキルフォルダを、ユーザー共通またはプロジェクト用のClaude Codeスキルディレクトリへコピーする。2. BlenderでMCPアドオンを有効にし、README記載のPython依存を用意する。3. Claude Codeの新しいセッションでスキルを使い、形状監査とクレイレンダーの品質ゲートを進める。テクスチャ反復を行う場合はAnyPainterから`anypainter-texturing`も導入する。

## 変更履歴

- 2026-12-27: 初回登録

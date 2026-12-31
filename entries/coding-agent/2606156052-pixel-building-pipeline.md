---
name: "Pixel Building Pipeline"
genre: "coding-agent"
url: "https://github.com/2606156052/pixel-building-pipeline"
repo: "2606156052/pixel-building-pipeline"
license: "MIT"
stars: 20
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 127
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・品質ゲートの実用性や再現性は独立確認していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138425150093812081"]
fetched_at: "2026-12-31T03:41:47.037842+00:00"
---

# Pixel Building Pipeline

## 出来ること

- READMEによると、キャラクターのピクセル高またはスプライト画像から建物の階高・ドアの通行幅などを設定し、壁、窓・ドア、屋根、手すり、プロップをモジュールとして組み立てる制作手順を提供する。ピクセル寸法・パレット・アンチエイリアス等の検査用スクリプトと、レイヤー付き`.aseprite`シーンおよびモジュールキットの出力スクリプトも含む。

## 目的・背景

- READMEは、テキストから建物全体を直接画像生成するとピクセル格子の不一致や編集・再利用の難しさが生じるとして、コード描画とモジュール設計、検証を組み合わせる目的を説明している。これはREADME上の説明であり、効果の独立検証はない。

## 依存関係

- README記載の前提はPython 3.9以上、Pillow、NumPy。`.aseprite`の構築・検証にはAseprite CLIが必要。画像生成サービス等はコンセプト参照用の任意設定とされている。

## 実行条件

- Agent Skills（`SKILL.md`）形式で、READMEはAntigravity、Claude Code、OpenAI Codex、Cursor、Gemini CLI、OpenCode等での利用を案内している。各エージェントでの実行確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをプロジェクトの`.agents/skills/pixel-building-pipeline`または案内されたユーザー用スキルディレクトリへcloneし、Python 3.9以上にPillowとNumPyを用意する。`.aseprite`出力を使う場合はAseprite CLIもPATHに設定する。README例では`python3 scripts/calc_scale_spec.py --char-height 48 --tile-grid 16 --stories 3 --out scale_spec.json`で寸法仕様を作成し、続けてブループリント検証、生成、パック出力・検査を行う。

## 変更履歴

- 2026-12-31: 初回登録

---
name: "PixelForge — 2D Pixel Art & Game Asset Agent Skill"
genre: "coding-agent"
url: "https://github.com/ervareza/agent-skill-pixel-art"
repo: "ervareza/agent-skill-pixel-art"
license: "MIT"
stars: 34
language: "Python"
created: "2026-07-21"
updated: "2026-11-26"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 2190
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131901916175290858"]
fetched_at: "2026-12-27T06:43:21.857563+00:00"
---

# PixelForge — 2D Pixel Art & Game Asset Agent Skill

## 出来ること

- READMEでは、Python製の2Dピクセルアート／ゲーム素材エンジンとして、レイヤー付き多方向キャラクター、Wang／Blobオートタイル、ピクセルVFX、RPGアイテム、9-slice UI、疑似3Dスプライト積層の生成を説明している。Aseprite（.aseprite）、Godot 4（.tres）、Unity、Phaser 3、RPG Maker MV/MZ、GIF、Indexed PNGへの出力を挙げている。README掲載の機能説明であり、生成結果の品質や各形式での実利用は独立確認していない。

## 目的・背景

- READMEは、AIエージェント向けのピクセルアート制作スキルと、再利用可能なPythonエンジン／CLIツール群として紹介している。Antigravity IDE、Claude Code、Codex CLI、Cursor、Gemini CLI、およびSKILL.md規約に対応するエージェントでの利用を案内している。

## 依存関係

- README記載では外部バイナリ依存はなく、Python 3.9以上とPillowが必要。依存指定はPillow>=9.0.0。

## 実行条件

- README記載の条件はPython 3.9以上とPillow。導入例は `pip install -r skills/pixel-art/requirements.txt`。CLI例として `python skills/pixel-art/scripts/pixel_studio.py info` や `character_gen.py`、`tileset_gen.py`、`vfx_gen.py` などを掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例：`python skills/pixel-art/scripts/pixel_studio.py info` でプリセットとパレットを確認。4方向・32pxのキャラクター生成例は `python skills/pixel-art/scripts/character_gen.py --archetype hero --size 32 --dirs 4 --actions idle,walk,run,attack --frames 8 --fps 10 --palette endesga-32 --output-dir ./out/hero --aseprite --export-layers --godot --rpgmaker --gif --preview --json`。実行結果はここでは検証していない。

## 変更履歴

- 2026-12-27: 初回登録

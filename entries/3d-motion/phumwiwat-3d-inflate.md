---
name: "AI 3D Asset Artist / 3d-inflate"
genre: "3d-motion"
url: "https://github.com/PHUMWIWAT/3d-inflate"
repo: "PHUMWIWAT/3d-inflate"
license: "MIT"
stars: 85
language: "Python"
created: "2026-12-07"
updated: "2026-12-11"
forks: 6
open_issues: 0
commits_30d: 48
commit_cadence: "daily"
commits_90d: 48
size_kb: 24907
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2131524438931763470"]
fetched_at: "2026-12-27T14:36:06.613156+00:00"
---

# AI 3D Asset Artist / 3d-inflate

## 出来ること

- READMEによると、PNGの輪郭をトレースして三角形分割し、輪郭からの距離に応じて膨らませ、背面を鏡映して閉じたUV付きメッシュを作成する。穴や複数の島、文字などを扱う機能、GLB/OBJ出力、Blenderでの最適化・プレビュー、PBR素材の適用、リグとアニメーション、FiveM向け出力も記載されている。これらはリポジトリ作者の説明であり、ここでは独立実行による動作確認はしていない。

## 目的・背景

- 画像や簡単なデザインから、FiveM（GTA V）向けの低ポリゴン3Dプロップを作るAgent Skill。READMEではRedM（RDR2）対応は予定とされている。

## 依存関係

- README記載の要件はPython 3.8以上。inflateにはnumpy、Pillow、opencv-python-headless、triangleが必要。プレビューと出力にはヘッドレス実行可能なBlender、GTA V形式の出力にはSollumzアドオンが必要。パーティクル効果にはCodeWalkerとGTA Vのインストールが任意で必要。Sand3DによるプロシージャルモデリングはPython 3.13または3.11でのインストールが任意とされている。

## 実行条件

- READMEでは、Node.js 22.20以上を使い、skills CLIで `npx skills add PHUMWIWAT/3d-inflate` を実行してSkillを導入する手順が案内されている。inflate用Python依存パッケージ、Blender、用途に応じたSollumz等は別途用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入例は `npx skills add PHUMWIWAT/3d-inflate`。inflateの要件として `python -m pip install numpy Pillow opencv-python-headless triangle` が示されている。具体的な画像からの生成コマンドはREADME本文の確認範囲に記載がないため、Skill内の手順を参照する。

## 変更履歴

- 2026-12-27: 初回登録

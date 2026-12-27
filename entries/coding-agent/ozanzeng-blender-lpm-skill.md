---
name: "Blender Low Poly Modelling Skill"
genre: "coding-agent"
url: "https://github.com/ozanzeng/blender-LPM-skill"
repo: "ozanzeng/blender-LPM-skill"
license: "MIT"
stars: 39
language: "Python"
created: "2026-08-28"
updated: "2026-08-29"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10591
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された作例のポリゴン数、検査結果、IoUなどは作者による報告で、独立した実測結果としては確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131856622637265190"]
fetched_at: "2026-12-27T07:33:06.776365+00:00"
---

# Blender Low Poly Modelling Skill

## 出来ること

- 短い依頼からローポリ素材を作るClaude Code向けスキル。寸法、三角形数の上限、配色、対象エンジンを指定し、パーツ分解、Pythonレシピによる組み立て、UV・マテリアル設定、検査用ビューのレンダー、検査、書き出しを行う構成がREADMEに記載されている。`.blend`、`.fbx`、テクスチャ、レンダーなどを出力例として挙げている。

## 目的・背景

- ゲーム向けローポリ素材の作成と確認を、編集可能なレシピを中心に進めるためのスキル。READMEでは、三角形数や寸法などの条件を指定し、生成後にレンダーを見てレシピを直す反復手順を説明している。

## 依存関係

- README記載の要件はBlender 4.2以降、ホスト側Python 3.9以降、Claude Codeなど`SKILL.md`を読めるエージェント。Blender MCPは任意で、ヘッドレス実行には不要とされている。

## 実行条件

- READMEではBlender 5.2 LTS、Windows 11、RTX 3070 Tiでのテストを記載。既定のBlenderインストール先は自動検出し、必要に応じて`BLENDER_EXE`を設定する。ヘッドレス実行を説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneまたはZIPで取得し、`skills/blender-lpm-skill`をプロジェクトの`.claude/skills/`へ配置する。その後、エージェントに素材名、実寸、三角形数上限、配色、出力先エンジンなどを自然言語で依頼する。生成物は`_work/<asset>/`に置かれると説明されている。

## 変更履歴

- 2026-12-27: 初回登録

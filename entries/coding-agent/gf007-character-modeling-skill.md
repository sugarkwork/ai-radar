---
name: "character-modeling-skill"
genre: "coding-agent"
url: "https://github.com/GF007/character-modeling-skill"
repo: "GF007/character-modeling-skill"
license: "unknown"
stars: 15
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 4533
archived: false
flags: ["unverified"]
risk_notes: "READMEではキャラクターモデル、元のBlender工程、完全なテクスチャ一式はリポジトリに含まれないと記載。デモや返修測定値は配布者の説明であり、独立検証はしていない。ライセンスはGitHub API上で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133789361753723350"]
fetched_at: "2026-12-24T10:42:55.968836+00:00"
---

# character-modeling-skill

## 出来ること

- READMEの説明では、キャラクター設定文・立ち絵・既存のリグ付きモデルから、必要な工程を選んでゲームキャラクターを制作・修正する。工程例は素体と高ポリゴンモデル、低ポリゴンのトポロジー、UVとPBR、リギングとアニメーション、エクスポート後の確認。任意のGLB清点スクリプトはメッシュ、三角面、位置属性、形状キー、スキニングの関節数、画像、アニメーション長、外部依存をJSONで列挙するが、実際の変形評価や外部リンクの読み込みはしない。

## 目的・背景

- ゲームキャラクター制作の実作から整理した中国語のCodex SkillとしてREADMEに説明されている。必要な工程を交付目標に合わせて選び、既存モデルの局所修正にも使う構成。

## 依存関係

- README記載のGLB清点スクリプトはPython 3.9以降の標準ライブラリを使用する。制作とレンダリングには対応するローカルツールが必要とされるが、具体的なツールや依存関係はREADMEに列挙されていない。

## 実行条件

- Skillはリポジトリをダウンロードして解凍し、character-modelingディレクトリ全体を ~/.codex/skills/ または対象プロジェクトの .agents/skills/ に配置し、新しい会話で $character-modeling と入力ファイル・納品要件を指定する。清点スクリプトはリポジトリのルートから `python skills/character-modeling/scripts/glb_summary.py "character.glb"` で実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリを取得・解凍し、character-modelingディレクトリをCodex Skillの配置先へコピーする。新しい会話で `$character-modeling` を指定し、立ち絵または既存モデルと希望する納品物・修正条件を添える。GLBのメタデータ確認には任意でPython 3.9以降から清点スクリプトを実行する。

## 変更履歴

- 2026-12-24: 初回登録

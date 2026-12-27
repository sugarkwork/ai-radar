---
name: "Code-Built Character Skill"
genre: "3d-motion"
url: "https://github.com/luccacerfz/code-built-character-skill"
repo: "luccacerfz/code-built-character-skill"
stars: 11
forks: 1
open_issues: 0
size_kb: 7512
language: "Python"
created: "2026-12-06"
updated: "2026-12-06"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/dextune/status/2131984964430561639"]
fetched_at: "2026-12-27T03:46:24.072763+00:00"
---

# Code-Built Character Skill

## 出来ること

- READMEによると、Warcraft Rumbleの Witch Doctor に着想を得たミニチュアを、コードでモデル化・テクスチャ作成・アニメーション化する。Blender用の `.blend`、three.js studio用の `.glb`、Unity向けの `.fbx` をビルド出力として挙げている。杖の追従、耳・ひげ・装飾品のスプリング、攻撃時のスピリットスカル、ポーション、ヒーリングトーテムのアニメーションを説明している。これらはREADMEの説明であり、独立した動作確認ではない。

## 目的・背景

- キャラクター制作の各段階をPython関数やビルド手順に結び付けて説明するサンプル。READMEにはシルエット設計、リグとポーズ、エフェクト追加、テクスチャ作成と出力確認の順で手順がある。

## 依存関係

- README記載のビルドにはBlender 4.4以降とNode.js 18以降が必要。Blenderに同梱のRigify add-onとexporterを使用するとしている。

## 実行条件

- リポジトリをcloneし、`plugins/code-built-character/skills/code-built-character/kit` で `npm ci`、`./build.sh`、`node tools/serve.mjs` を実行する手順。Blender実行ファイルをスクリプトが見つけられない場合は `BLENDER` にパスを設定する。READMEはBlender 4.5.12 LTSおよび5.2.2 LTSでテストしたと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blender 4.4以降とNode.js 18以降を用意する。2. リポジトリをcloneし、kitディレクトリへ移動する。3. `npm ci` と `./build.sh` を実行する。4. `node tools/serve.mjs` を起動し、three.js studioでアニメーションやシルエットを確認する。編集時はREADMEの案内に従い、インストール済みプラグインの `kit/` を編集前にプロジェクトへコピーする。

## 変更履歴

- 2026-12-27: 初回登録

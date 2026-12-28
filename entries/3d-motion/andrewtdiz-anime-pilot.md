---
name: "Anime Pilot"
genre: "3d-motion"
url: "https://github.com/andrewtdiz/anime-pilot"
repo: "andrewtdiz/anime-pilot"
license: "MIT"
stars: 710
language: "TypeScript"
created: "2026-12-26"
updated: "2026-12-26"
forks: 82
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 2524
archived: false
flags: ["unverified"]
risk_notes: "README記載の生成時間、三角形数、出力サイズ、表示・動作や編集結果は作者の説明で、独立した実機検証は未実施。READMEでは参照画像はMITライセンスの例外とされている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ibrahim_ceutics/status/2137413618492686525"]
fetched_at: "2026-12-28T07:04:46.143721+00:00"
---

# Anime Pilot

## 出来ること

- Clay Engineで、身体・顔・髪・衣服の形状、骨格とウェイト、歩行動作をTypeScriptのコードと数値テーブルから構成する。目はカーブと色を使うシェーダーで描画し、髪とコートはスプリングで揺らす。READMEはモデルが約253,000三角形であること、6種類の歩行ペースがあること、初回実行で15 MBのGLBを生成すると説明している。これらの数値や効果はREADME上の作者説明。

## 目的・背景

- 固定メッシュを作る代わりに、描画から測った数値テーブルを編集してキャラクター形状や歩行を再生成できるようにする。リポジトリには測定元の参照画像と、形状・シェーディング・顔・髪・衣服・動作の作り方を案内するClaude Codeスキルが含まれる。参照画像はREADMEでMITライセンスの対象外と明記されている。

## 依存関係

- READMEが示す実行環境はClay 0.5.8。テクスチャ画像のうち2点を描くツールはPythonとPillowを使うと説明されている。

## 実行条件

- リポジトリのフォルダーで `clay run` を実行する。初回実行で `assets/models/pilot.glb` を生成してビューアーを開くとREADMEに記載。Claude Codeスキルはリポジトリをcloneすると自動認識され、別プロジェクトでは `.claude/skills/` または `~/.claude/skills/` にコピーする手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Clay 0.5.8を用意し、リポジトリのフォルダーから `clay run` を実行する。READMEの例では `models/coat.ts` の `HEM` にある高さの値を変更して再実行すると、コートの丈が変わる。ビューアーでは左右矢印で歩行ペースを変更し、ドラッグで視点を回す。

## 変更履歴

- 2026-12-28: 初回登録

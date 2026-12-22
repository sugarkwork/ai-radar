---
name: "Nano Banana 3 → Playable HD-2D Pixel Scene Pipeline"
genre: "3d-motion"
url: "https://github.com/dominonotesexpert/hd2d-nano-banana-3-pipeline"
repo: "dominonotesexpert/hd2d-nano-banana-3-pipeline"
license: "unknown"
stars: 8
language: "HTML"
created: "2026-12-09"
updated: "2026-12-09"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 5545
archived: false
flags: ["unverified"]
risk_notes: "記載された機能・画質・性能・Godot 4.7.2での動作はREADME上の作者の説明で、独立した実用・再現性確認はありません。ライセンスは確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135208453656223912"]
fetched_at: "2026-12-22T08:35:29.224916+00:00"
---

# Nano Banana 3 → Playable HD-2D Pixel Scene Pipeline

## 出来ること

- READMEによると、2Dコンセプト画像からGodot 4用シーンとオフライン再生可能なWebGL2プレビューを生成するパイプラインです。深度・法線・背景プレート画像を追加すると、建物ごとのパララックスや法線を使ったライティングを有効にできると作者は説明しています。性能や画質の独立検証はありません。

## 目的・背景

- 作者は、単一の深度メッシュで生じる画像の伸びや、滑らかな法線マップによる画素表現の変化などを課題として挙げ、複数のZ平面、深度マップ処理、法線の量子化などの対策を説明しています。これらの効果はREADME上の説明です。

## 依存関係

- README記載のPython依存関係はPillowとNumPyです。深度・法線・背景プレートの生成には、READMEが案内するNano Banana 3用プロンプトを使う方法が記載されています。Godotプロジェクトを開く場合はGodot 4.3以降とされています。

## 実行条件

- README記載の手順ではPython 3でCLIを実行します。GodotプロジェクトはGodot 4.3以降で開き、Godot 4.7.2のgl_compatibility / OpenGL 4.1で確認したと作者は述べています。WebGL2プレビューはローカルで開け、ビルドやCDNは不要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install -r requirements.txt` を実行します。2. 必要に応じて `prompts/NB3_PROMPTS.md` のプロンプトで深度・法線・背景プレートを用意します。3. `python3 scripts/convert_any_2d_to_hd2d.py --image my_scene.png --walk-y 0.72 --out output/my_scene` を実行します。生成物のWebGL2プレビューは `output/my_scene/preview_webgl2.html`、Godotプロジェクトのインストールを指定した場合は `godot_project/project.godot` とされています。

## 変更履歴

- 2026-12-22: 初回登録

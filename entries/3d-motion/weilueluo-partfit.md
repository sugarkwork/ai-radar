---
name: "PartFit"
genre: "3d-motion"
url: "https://github.com/weilueluo/partfit"
repo: "weilueluo/partfit"
license: "Apache-2.0"
stars: 97
language: "Python"
created: "2026-12-08"
updated: "2026-12-14"
forks: 8
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 8066
archived: false
flags: ["unverified"]
risk_notes: "READMEの品質・速度・比較値は作者が示した評価で、独立検証は未確認。README添付本文が末尾で途切れているため、ライセンス節の残りの条件は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131720728617631941"]
fetched_at: "2026-12-27T09:41:22.060216+00:00"
---

# PartFit

## 出来ること

- 複数方向の正投影画像、ベースの3Dモデル、未配置のパーツメッシュから、各パーツの姿勢や位置を推定して組み立て、単一GLBまたはパーツ別GLBとassembly.jsonを出力する。READMEはキャラクター、クリーチャー、乗り物、プロップを対象例として挙げ、ベースのリグとアニメーションを保持すると説明している。

## 目的・背景

- パーツを手作業で配置せず、画像上の見え方に合うよう既存メッシュを複数視点から最適化することを目的とする。READMEによると、処理はカメラ調整、パーツの検出・対応付け、姿勢推定、共同最適化、レイヤー順序付けと出力の段階で構成される。品質や速度の数値はREADMEに掲載された作者の評価であり、独立検証は未確認。

## 依存関係

- READMEのQuickstartはGPU用依存関係を `pip install -e ".[gpu]"` で導入する手順を示す。Gemini APIキーとFAL APIキーは任意とされ、キーなしではローカルのSAM 2.1を使う説明がある。READMEはPyTorch、NVIDIA Warp、DINOv2、SAMも処理説明に記載している。

## 実行条件

- README記載の要件はPython 3.11以上。入力フォルダーに `front`、`left`、`back`、`right` の正投影ビュー、`base.glb`、各パーツごとのGLB、軸指定の `meta.json` を用意する。GPU利用の導入例が示され、Colabデモの対応GPUとしてT4、L4、A100を記載。Blender連携は別パッケージのBlender 4.2+拡張として案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして `cd partfit`、`pip install -e ".[gpu]"` を実行。入力フォルダーを用意した後、CLIでは `partfit assemble my_scene --out output_dir`、Pythonでは `from partfit import assemble_scene` に続けて `assemble_scene("my_scene", "output_dir", output_mode="both")` を実行する。

## 変更履歴

- 2026-12-27: 初回登録

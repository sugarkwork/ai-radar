---
name: "WrapFit Rig"
genre: "3d-motion"
url: "https://github.com/criel2019/wrapfit-rig"
repo: "criel2019/wrapfit-rig"
stars: 33
forks: 6
open_issues: 0
size_kb: 8478
language: "Python"
created: "2026-12-11"
updated: "2026-12-11"
archived: false
license: "MPL-2.0"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133593070574715188"]
fetched_at: "2026-12-25T02:03:57.636942+00:00"
---

# WrapFit Rig

## 出来ること

- 原本リグの体のスキニングを人型GLBへ転写し、編集可能なBlenderリグとベイク済みglTFアニメーション1本を生成する。標準人型ボーン名は自動対応付けされる。Blender内で関節を移動した後、指定位置を維持してウェイトと補正を再計算できる。補助ボーンとポーズ補正シェイプキーの転写も設定可能。衣服衝突、布シミュレーション、髪の物理、顔リギング、手足の接触補正は含まない。

## 目的・背景

- 作者の説明では、原本と体型の異なる人型キャラクターに既存のスキニングを再利用するためのツール。形状からランドマークを検出し、RBF初期化と表面登録を行う。対応の信頼度が低い頂点では周囲からウェイトと変位を補間する。A姿勢の入力は腕をT姿勢へ上げて再フィットする。関節検出が難しい形状では失敗する可能性があり、最終アニメーションの貫通確認は別途必要。

## 依存関係

- Blender、独立したPython、MSVC x64 C++ツール、Windows SDKが必要とされる。初回は同梱Pinocchioソースをビルドする。Python依存パッケージはrequirements.txtで指定される。既存の互換EXEとDLLを使う場合はMOTIONROOM_RIG_EMBEDDING_EXEを指定できる。コンパイラやモデルは自動取得しない。

## 実行条件

- Windows x64。README記載の試験環境はBlender 5.2.1 LTS、Python 3.13.5、NumPy 2.3.5、SciPy 1.17.0。原本はZ-upの人型リグ（.blend、.fbx、.glb、.gltf）。対象GLBはメートル単位、正面+Z、T/A姿勢で、指と両脚が分離し、体が連続した単一メッシュであること。三角形とテクスチャを内包し、親変換を適用する。Draco、外部URI、ボーン直結装飾は非対応。素材は別途用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 原本リグと対象GLBを用意する。新規仮想環境を作る場合は `python -m pip install -r requirements.txt` を実行する。
2. `python rig.py --doctor` で環境を確認する。
3. `python rig.py --target "avatar.glb" --source "source_rig.blend" --out "results/avatar"` を実行する。出力先は空にする。BlenderがPATHにない場合は `--blender` または `BLENDER` を設定する。
4. Blender内で編集する場合はREADMEのextension buildとinstall-file手順でアドオンを導入し、NパネルのWrapFitから原本を指定して準備確認、リグ作成を行う。関節移動後に「再フィット」を実行する。手描きウェイトと編集済み補正キーは引き継がれない。
5. report.jsonの測定値と出力トラック検査、動作中のシルエットを確認する。

## 変更履歴

- 2026-12-25: 初回登録

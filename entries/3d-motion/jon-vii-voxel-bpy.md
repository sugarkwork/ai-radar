---
name: "voxel-bpy"
genre: "3d-motion"
url: "https://github.com/Jon-Vii/voxel-bpy"
repo: "Jon-Vii/voxel-bpy"
license: "MIT"
stars: 13
language: "Rust"
created: "2026-11-25"
updated: "2026-12-15"
forks: 0
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 100
size_kb: 41978
archived: false
flags: ["unverified"]
risk_notes: "READMEではLinux x86_64でビルド・テスト済み、macOSとWindowsは実装済みだが未テストとされている。Pythonスクリプトはサンドボックス化されずユーザー権限で実行される。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136794165359034490"]
fetched_at: "2026-12-26T22:33:20.246405+00:00"
---

# voxel-bpy

## 出来ること

- Blenderを起動せず、独自のbpy、mathutils、bmesh実装でBlender Pythonスクリプトを処理し、ボクセル、箱型、ローポリ素材を作成できます。CPUで静止画のコンタクトシートやアニメーションをレンダリングし、形状・テクセル配置・アニメーション・リグを検査して、GLB/glTF、OBJ、MagicaVoxel VOX、Blockbench BBMODELなどへ入出力できます。出力を再インポートして差分を確認するverifyコマンドもあります。README記載の対応範囲には制限があり、Geometry Nodes、カーブ、テキスト、ブーリアンなどは未対応です。

## 目的・背景

- Blender-Pythonによるブロック調3D素材の作成、プレビュー、検査、形式変換を、Blender本体やGPUなしでCLIから行うためのツールです。READMEはコーディングエージェントからCLIを使う方法も案内しています。

## 依存関係

- Rustツールチェーンでソースからビルドします。Pythonスクリプト実行にはシステムPython 3.11以降が必要で、標準ライブラリのみを使うとREADMEに記載されています。BlenderとGPUは不要です。

## 実行条件

- READMEのビルド例はLinux x86_64。macOSとWindows向けのパスおよびPython検出処理は実装済みですが未テストです。Pythonスクリプトはユーザー権限で実行され、サンドボックス化されません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustツールチェーンを用意し、`git clone https://github.com/Jon-Vii/voxel-bpy`、`cd voxel-bpy`、`cargo build --release`でビルドします。ビルド後は`target/release`をPATHに追加し、`voxel-bpy new -o fox.py --style pixel`でスクリプトを作成、`voxel-bpy render fox.py -o fox.png`でプレビュー、`voxel-bpy lint fox.py`で検査できます。

## 変更履歴

- 2026-12-26: 初回登録

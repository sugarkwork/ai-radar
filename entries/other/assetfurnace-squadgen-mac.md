---
name: "squadgen-mac"
genre: "other"
url: "https://github.com/AssetFurnace/squadgen-mac"
flags: ["unverified"]
risk_notes: "性能と品質の数値は作者報告。32 GB Apple Silicon Macのfandisk.plyによる測定で、他の形状への一般化は未確認。作者は詳細な有機キャラクター形状を不向きとしている。"
repo: "AssetFurnace/squadgen-mac"
stars: 8
forks: 0
open_issues: 0
size_kb: 672
language: "Shell"
created: "2026-12-09"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133366580423667833"]
fetched_at: "2026-12-25T07:57:12.854116+00:00"
---

# squadgen-mac

## 出来ること

- 作者の説明では、SQuadGenの拡散処理とQuadToolsによるクアッド抽出をApple Silicon上で実行する。PLY・OBJ・GLBを入力でき、抽出メッシュ、CDF可視化、品質指標、工程別時間を出力する。

## 目的・背景

- Linux/CUDA向けSQuadGenをmacOS MPSとC++17に移植する。MPSのfloat32対応、PyTorchによる点サンプリング、Apple Clang向け修正をパッチとして提供する。作者はCAD部品、機械部品、単純な彫刻形状を適用先として挙げている。

## 依存関係

- macOS、Apple Silicon、git、cmake、uvまたはpython3.11が前提。セットアップは上流SQuadGenとQuadToolsを取得し、パッチ適用、C++17ビルド、仮想環境作成、約4.10 GBのチェックポイント取得を行うとREADMEに記載されている。

## 実行条件

- CUDA依存なし。作者の測定は32 GB Apple Silicon Mac、torch 2.15.0 MPS、float32、--mix_precision 0。fandisk.plyでは14,496三角形から6,688面を抽出し、純クアッド率100%、総時間466.7秒と報告。詳細な手・顔・細い四肢などは標準重みで簡略化される可能性がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをgit cloneし、squadgen-macへ移動。./setup_mac.sh を実行後、./run_mac.sh SQuadGen/examples/test_data/fandisk.ply fandisk_test を実行する。出力先は results/<run_name>/<mesh_name>/gen_000/。

## 変更履歴

- 2026-12-25: 初回登録

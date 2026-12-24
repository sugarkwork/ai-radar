---
name: "Geometry as Address (GEAR)"
genre: "video-gen"
url: "https://github.com/zju3dv/geometry-as-address"
repo: "zju3dv/geometry-as-address"
license: "unknown"
stars: 49
language: "Python"
created: "2026-09-28"
updated: "2026-12-17"
forks: 1
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 47484
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133744059315589477"]
fetched_at: "2026-12-24T14:14:49.405964+00:00"
---

# Geometry as Address (GEAR)

## 出来ること

- カメラ制御動画生成の推論パイプラインを提供する。各ターゲット区間について、フレームごとの幾何情報から履歴フレームとのパッチ対応を作り、Invisible Octreeで遮蔽された対応を除外し、Geometric Correspondence Attention（GCA）でノイズ除去中のターゲット特徴に履歴特徴を注入する。生成したフレームは履歴に追加される。READMEは、カメラが以前見た場所に戻る長時間生成を用途として説明している。

## 目的・背景

- 長時間のカメラ制御動画生成で、以前の視覚情報を参照してシーンの一貫性を保つことを目指す研究実装。README記載の推論用チェックポイントには、フレームレベルDiT向けLoRA、GCAモジュール、任意のcamera adapterが含まれる。READMEではcamera adapterが生成フレームのコントラストと明るさを改善すると報告しているが、これは作者の説明であり独立評価ではない。

## 依存関係

- READMEの初期化手順はPython 3.11のconda環境を作り、`bash run_init_env.sh`でモジュールを導入し、使用する重みをダウンロードする。重みにはDepth Anything 3、GEAR、MoGe 2のsky mask抽出用モデル、Wan2.1-I2V-14B-480Pが挙げられている。camera adapterと`warp_latent_adapter.safetensors`は任意。サードパーティコンポーネントはそれぞれのライセンスに従う。

## 実行条件

- READMEではCUDA 12.4のNVIDIA 96GB GPU 1基で推論を確認したと記載し、832×480・32フレームの生成に約60GB VRAMが必要としている。デモコマンドはGPU数が40を割り切る必要があるとしている（例: 1、2、4、8）。独自データでは初期画像、各ターゲットフレームのカメラ内部パラメータとOpenCV camera-to-world姿勢、区間ごとのフレーム数とテキストプロンプトを用意する。`poses.npy`の軌道スケールは初期画像からMoGeが予測する深度に合わせる必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリをcloneし、Python 3.11のconda環境を作成・有効化して`bash run_init_env.sh`を実行する。付属デモは`bash run_demo.sh --data_dir data/demo --scene_dir polish-mountain-wooden-houses --max_chunk -1 --checkpoint_dir models_weight --output_dir outputs/demo/ --gpu_ids 0 1 2 3 4 5 6 7 --guidance_scale 5.0 --shift 5.0 --num_inference_steps 50 --use_invisible_octree`で実行する。独自データのディレクトリ形式と`prompts.txt`の区間別フレーム数・プロンプト形式はREADMEのQuick Startを参照。

## 変更履歴

- 2026-12-24: 初回登録

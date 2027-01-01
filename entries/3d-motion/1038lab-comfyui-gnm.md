---
name: "ComfyUI-GNM"
genre: "3d-motion"
url: "https://github.com/1038lab/ComfyUI-GNM"
repo: "1038lab/ComfyUI-GNM"
license: "GPL-3.0"
stars: 79
language: "Python"
created: "2026-12-24"
updated: "2026-12-28"
forks: 12
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 171
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138787539087421747"]
fetched_at: "2027-01-01T13:18:38.530982+00:00"
---

# ComfyUI-GNM

## 出来ること

- 公式READMEによると、動画から顔の729点のランドマーク、383次元の表情、視線を取得し、表情・頭部動作・視線をターゲットポートレートへリターゲットできます。同一のGNM_DATAからstudio_clay、normals、depthなどの描画を行えます。またGNM Data Cacheで.gnm.npzとして保存・再読込し、動画を再トラッキングせずにスタイル変更やリターゲットを試せます。これらの性能・品質に関する記述はREADMEの説明であり、独立実測ではありません。

## 目的・背景

- Google GNM v4をComfyUIのノードとして利用し、顔の動作取得、ポートレートへの転写、ガイド画像・動画の生成、取得済みデータの再利用を行うプロジェクトです。READMEはAI動画のモーション制御やポートレートアニメーションのワークフローを用途として挙げています。

## 依存関係

- READMEの説明ではComfyUIのPyTorch環境内で動作し、別の仮想環境、JAX、TensorFlow、onnxruntime-gpu、nvdiffrast、Mitsubaのコンパイルを必要としないとされています。追加モデルや個別ノードの依存関係の全容は、提供されたREADME抜粋からは確認できません。

## 実行条件

- ComfyUI環境での実行を想定しています。READMEはGPU上での実行を説明していますが、対応GPU、VRAM、OS、ComfyUIの必要バージョンは提供されたREADME抜粋から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のデータ再利用手順: GNMノードで動画を処理してGNM_DATAを得る → GNM Data Cacheをmode=saveにして.gnm.npzアーカイブへ保存 → 後でmode=loadで読み込む → GNM Render等へ接続して描画・スタイル変更を行う。保存データから動画を再トラッキングせずに処理できるという説明はプロジェクトREADMEに基づきます。

## 変更履歴

- 2027-01-01: 初回登録

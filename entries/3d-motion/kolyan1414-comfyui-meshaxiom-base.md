---
name: "ComfyUI MeshAxiom Base"
genre: "3d-motion"
url: "https://github.com/Kolyan1414/ComfyUI-MeshAxiom-Base"
repo: "Kolyan1414/ComfyUI-MeshAxiom-Base"
flags: ["unverified"]
risk_notes: "README記載の機能・設定・VRAM目安は配布者の説明です。実機での動作や再現性は未確認です。添付READMEはVRAM表の途中で途切れており、後続の記載は確認できていません。ライセンスはGitHub API上で不明です。 GitHub APIでライセンスを確認できていません。"
stars: 9
forks: 1
open_issues: 0
size_kb: 200
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135269107130053063"]
fetched_at: "2026-12-22T08:31:27.592162+00:00"
---

# ComfyUI MeshAxiom Base

## 出来ること

- READMEによると、画像1枚と目標面数を条件に三角形メッシュを生成します。ComfyUIのネイティブMESH出力をSaveGLBへ渡せます。これらはREADMEの説明であり、実機確認はしていません。

## 目的・背景

- MeshAxiom-BaseをComfyUIのカスタムノードから使うためのパックです。READMEでは、頂点配置とトポロジー予測を別段階として実行できると説明しています。

## 依存関係

- READMEは、標準的なComfyUI環境で追加のPythonパッケージやバージョン固定なしに使えると説明しています。背景除去チェーンを使う場合は、別途BiRefNetノード用の重みが必要とされています。

## 実行条件

- README記載の手順では、ComfyUIのcustom_nodesへリポジトリを配置し、頂点モデル・トポロジーモデル・VAEの重みをComfyUIのモデルフォルダへ置いて再起動します。入力画像は黒背景を想定し、任意解像度の画像を黒い512×512キャンバスへ収めると説明されています。必要VRAMの表は添付READMEが途中で切れているため、全体を確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodes/ComfyUI-MeshAxiom-Baseへcloneするか、同フォルダへコピーします。2. READMEの例に従い、Hugging Faceからmeshaxiom_vertex_bf16.safetensors、meshaxiom_topology_bf16.safetensors、meshaxiom_vae.safetensorsをComfyUI/models以下へ取得します。3. ComfyUIを再起動します。4. example_workflows/meshaxiom_image_to_mesh.jsonを開き、LoadImage → MeshAxiom Generate → MeshToFile3D → SaveGLBなどのノードを接続します。

## 変更履歴

- 2026-12-22: 初回登録

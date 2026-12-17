---
name: "DUSt3R"
genre: "3d-motion"
url: "https://github.com/naver/dust3r"
repo: "naver/dust3r"
license: "unknown"
stars: 7430
language: "Python"
created: "2024-02-21"
updated: "2025-09-24"
forks: 772
open_issues: 151
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 654
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は対象をRust/WebGPUの3D Gaussian Splattingエンジンと説明し、動画からカメラ姿勢・スプラット・Blenderメッシュを生成すると主張する。一方、対象リポジトリのREADMEはDUSt3RのPythonによる画像ベース3D再構成を説明している。 投稿のRust/WebGPUや動画からBlenderメッシュを生成するという説明は、対象リポジトリのREADMEでは確認できず、READMEにはPython実装、画像入力、CUDAを使う環境例が記載されています。投稿の説明とDUSt3Rの機能を混同しないでください。記載手順の実機動作は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/kenonews/status/2132991921714823341"]
fetched_at: "2026-12-17T02:39:37.224143+00:00"
---

# DUSt3R

## 出来ること

- DUSt3Rは、同じシーンを写した複数画像から3D再構成を行う公式実装です。READMEには、画像ペアの推論、3D点の予測、複数画像のグローバルアラインメントを使う例があります。投稿にあるRust/WebGPU実装や動画からのBlenderメッシュ生成は、このリポジトリのREADMEでは確認できません。

## 目的・背景

- READMEはDUSt3Rを「Geometric 3D Vision Made Easy」の公式実装と説明しています。

## 依存関係

- READMEのconda環境例はPython 3.11、cmake 3.14.0、PyTorch、torchvision、CUDA 12.1およびrequirements.txtを使います。CUDA用RoPEカーネルのコンパイルは任意です。Dockerでの実行方法も記載されています。

## 実行条件

- READMEには、CUDAを既定デバイスとするデモと使用例、およびDockerでCUDAなしで動かす手順もあります。使用例の入力は画像リストで、モデルチェックポイントを使用します。実機での動作は未確認です。コードはCC BY-NC-SA 4.0（非商用）と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のconda例では、リポジトリをrecursive cloneし、Python 3.11とcmake 3.14.0の環境を作成して、環境に合ったPyTorch/CUDA、requirements.txtを導入します。チェックポイント取得後、`python3 demo.py --model_name DUSt3R_ViTLarge_BaseDecoder_512_dpt`でデモを起動します。詳細なコマンドとDocker手順は公式READMEを参照してください。

## 変更履歴

- 2026-12-17: 初回登録

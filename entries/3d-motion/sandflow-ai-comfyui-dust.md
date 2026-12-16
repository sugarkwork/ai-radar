---
name: "Dust for ComfyUI"
genre: "3d-motion"
url: "https://github.com/Sandflow-ai/comfyui-dust"
repo: "Sandflow-ai/comfyui-dust"
license: "Apache-2.0"
stars: 52
language: "Python"
created: "2026-12-11"
updated: "2026-12-16"
forks: 5
open_issues: 0
commits_30d: 27
commit_cadence: "daily"
commits_90d: 27
size_kb: 1254
archived: false
flags: ["unverified"]
risk_notes: "投稿の3DCodeBench・CADBench・Sand3D-Benchでの性能比較と「単一GPUで数千件をローカル生成」という主張は、添付READMEでは確認できない。READMEのベンチマーク記述はSandflow自身の評価であり、独立実測ではない。配布ウェイトはCC BY-NC 4.0で、コードのApache-2.0とは異なる。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ThiboNeveu/status/2132813383783141429"]
fetched_at: "2026-12-16T00:43:16.380400+00:00"
---

# Dust for ComfyUI

## 出来ること

- Dustを使い、短いテキストまたは同じ物体の1〜4枚の画像から、編集可能なPythonプログラム（sand3dプログラム）を生成する。ComfyUI拡張がプログラムを別プロセスで実行し、GLBを出力する。READMEによると、出力できるのは色とマテリアルを含むモデルで、画像テクスチャには対応しない。動物・人物・生物、大規模な組立品、情報量の多い写真では結果が不安定になりやすく、数％のプログラムは実行に失敗すると記載されている。

## 目的・背景

- 画像やテキストから、部品ごとの寸法やマテリアルを持つ編集可能な3Dプログラムを作り、GLBとして利用するためのComfyUI拡張。READMEはDustをSandflowのモデルとして説明している。

## 依存関係

- ComfyUI 0.47.0以降、NVIDIA GPU、システムRAM 32 GBが必要。初回のSand3D Execute実行時にはインターネット接続が必要で、約410 MBのPython環境を取得する。Linuxでは完全な隔離にbubblewrapが必要。WindowsではVisual C++ Redistributable x64が必要。macOSは未テスト。

## 実行条件

- README記載のGPU別目安は、9B int8がRTX 30以降で12 GB以上、RTX 20／GTX 16／T4で16 GB以上。9B w4a8はRTX 30以降で10〜11 GB、4B int8は8〜9 GB（RTX 20／GTX 16／T4では最大15 GB）、2B bf16は8 GB未満・Apple Silicon・CPU向け、9B bf16は24 GB以上。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `ComfyUI/custom_nodes/`で `git clone https://github.com/Sandflow-ai/comfyui-dust comfyui_dust` を実行する。pip installは不要。2. READMEに示されたDustモデルを `ComfyUI/models/text_encoders/` にダウンロードする。3. ComfyUIを再起動し、Browse Templates → Extensions → comfyui_dustから `dust_image_to_glb` または `dust_text_to_glb` を開く。画像またはテキストを指定してRunを押す。出力先は `ComfyUI/output/3d/`。

## 変更履歴

- 2026-12-16: 初回登録

---
name: "ComfyUI-SHARP-Portrait"
genre: "3d-motion"
url: "https://github.com/lueluelue12138/ComfyUI-SHARP-Portrait"
repo: "lueluelue12138/ComfyUI-SHARP-Portrait"
license: "MIT"
stars: 21
language: "JavaScript"
created: "2026-11-22"
updated: "2026-12-15"
forks: 2
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 10
size_kb: 5683
archived: false
flags: ["unverified"]
risk_notes: "README記載の開発環境はWindows、Python 3.12、NVIDIA CUDA、ComfyUI 0.42.5、フロントエンド1.55.18、12 GB VRAMのノートPC。他環境は未検証。単一画像に写らない領域はモデルが推測し、顔・服・背景が変わる場合がある。高解像度や長い軌跡の負荷、および再構成品質は体系的に検証されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2125033407503798299"]
fetched_at: "2026-12-27T20:00:06.804020+00:00"
---

# ComfyUI-SHARP-Portrait

## 出来ること

- 人物写真1枚からGaussian splatを作り、3Dカメラを操作して新しい視点を選べる。新視点画像をQwenとSplat Repairで補修し、原画像やアップロードした特写を参照した局所精修もできる。カメラのキーフレームと補間を使った逐フレームの画像出力にも対応する。

## 目的・背景

- 単一写真から人物の新しい視点を作り、カメラ位置を対話的に調整して補修・精修するためのComfyUIノードとワークフロー。READMEは、見えていない領域をモデルが推測するため、顔・服・背景が変化する可能性を明記している。

## 依存関係

- README記載のワークフローには本リポジトリのノードに加え、Goohaitools-comfyui、rgthree-comfy、ComfyUI-Easy-Useが必要。SHARP用Python環境とSHARPモデル、Qwen Image 2.1関連モデル、Splat Repair LoRAも案内されている。詳細なファイル名と配置先はREADMEの「モデル」表を参照。

## 実行条件

- READMEで検証済みとされる開発環境はWindows、Python 3.12、NVIDIA CUDA、ComfyUI 0.42.5、フロントエンド1.55.18、12 GB VRAMのノートPC。その他のプラットフォームは未検証。SHARPは別プロセスで実行でき、専用環境を使う場合はPORTRAIT_SHARP_PYTHONにPython実行ファイルのパスを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのルートでリポジトリをcustom_nodes/ComfyUI-SHARP-Portraitへcloneし、requirements.txtをComfyUIが使うPythonでインストールする。必要なSHARP環境、モデル、依存ノードを用意して再起動し、README記載のワークフローJSONを読み込む。人物写真を入力して「① 建高斯」、プレビューで視点を調整し、「② 修复当前机位」で補修する。

## 変更履歴

- 2026-12-27: 初回登録

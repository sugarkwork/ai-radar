---
name: "ComfyUI-PoseDepth"
genre: "3d-motion"
url: "https://github.com/salttaro-salttaro/ComfyUI-PoseDepth"
flags: ["unverified"]
risk_notes: "ライセンスは取得情報では不明。写真からの推定では、隠れた手足や特殊な撮影角度で調整が必要になる場合があると作者は記載している。 GitHub APIでライセンスを確認できていません。"
repo: "salttaro-salttaro/ComfyUI-PoseDepth"
stars: 12
forks: 0
open_issues: 0
size_kb: 2147
language: "Python"
created: "2026-12-16"
updated: "2026-12-19"
archived: false
license: "unknown"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134151745668575426"]
fetched_at: "2026-12-22T13:43:17.138806+00:00"
---

# ComfyUI-PoseDepth

## 出来ること

- 写真1枚から汎用3Dマネキンのポーズを推定する。16個の関節ハンドルと英語・中国語の指示でポーズを編集できる。カメラを上下に回し、深度マップや骨格画像をワークフローに出力できる。深度ブラシで輪郭を修正できる。人物の外見や背景は生成ワークフロー側で扱う。

## 目的・背景

- ポーズと視点を編集し、画像生成用の深度・骨格ガイドを作るためのComfyUIカスタムノード。作者は衣服の輪郭を深度ブラシで調整する例を示している。

## 依存関係

- ComfyUIのV3 node APIとMESH対応が必要。写真入力にはSAM3D Bodyのノードと別途取得する重みが必要。任意の人物検出にはyolov10m.onnxとonnxruntimeを使用できる。立ち姿と深度ブラシのデモには重みやLLMの設定は不要。

## 実行条件

- 作者によるテスト環境はLinux、ComfyUI 0.49.3、frontend 1.61.21、Python 3.13。Windows portable向けの手順も掲載されている。ComfyUIと同じPython環境を使う。写真入力用の重みはプラグインに含まれない。

対応言語: ポーズ指示の入力は英語・中国語。（出典: https://github.com/salttaro-salttaro/ComfyUI-PoseDepth）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIルートで環境を有効化し、`git clone https://github.com/salttaro-salttaro/ComfyUI-PoseDepth.git custom_nodes/ComfyUI-PoseDepth` を実行する。プラグインに移動し、`python -m pip install -r requirements.txt`、`python scripts/check_setup.py` を実行する。ComfyUIを再起動してブラウザーを再読み込みし、`example_workflows/PoseDepth.json` をキャンバスに置いて実行する。Open pose editorから関節を編集し、Apply to nodeで反映する。写真入力にはREADMEのEnable photo inputに従って重みを配置し、`--verify-model` で確認する。

## 変更履歴

- 2026-12-22: 初回登録

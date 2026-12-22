---
name: "VLX-Seek 1.5-10B GGUF"
genre: "model-serving"
url: "https://huggingface.co/Asher-1/VLX-Seek-1.5-10B-GGUF"
model: "Asher-1/VLX-Seek-1.5-10B-GGUF"
license: "apache-2.0"
downloads: 10212
likes: 4
created: "2026-10-20"
updated: "2026-11-01"
flags: ["unverified"]
risk_notes: "元投稿のNVIDIA約12GB VRAM／Mac 24GB以上の統一メモリという要件は、対象モデルカードで確認できません。配布者のREADMEにあるRTX 4090での比較結果やトークン一致の記述は配布者の報告で、独立検証ではありません。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/wquguru/status/2122498200305344965"]
fetched_at: "2026-12-22T12:20:54Z"
---

# VLX-Seek 1.5-10B GGUF

## 出来ること

- 配布者の説明では、VLX-Seek 1.5-10BのGGUF重みをC++17/GGMLの推論ランタイムで動かし、画像中の物体検出・領域参照を行う構成です。READMEは公式Pythonバックエンドとの比較結果も報告していますが、ここでは配布者の記載として扱います。

## 目的・背景

- 元投稿はこの配布物をコミュニティ版GGUF量子化モデルとして紹介しています。対象モデルカードは、公式のomlab/VLX-Seek-1.5-10Bから変換した重みと説明しています。

## 収録ファイル

- README記載の主要ファイルは、LLMのf16版（17.9 GB）とq8_0版（9.5 GB）、vision stackのf16版（2.02 GB）とq8_0版（1.35 GB）、WeDetect-Uni検出器のf32版（431 MB）などです。READMEによると実行時に必要なのは検出器f32、vision stack、LLMの3ファイルです。

## 実行条件

- READMEの例はCUDAビルドを使い、`cmake -S cpp_ggml -B cpp_ggml/build-cuda -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release`、続けて`cmake --build cpp_ggml/build-cuda --parallel 8`を実行します。推論時にPythonは不要との説明です。元投稿にあるNVIDIA約12GB VRAM／Mac 24GB以上という目安は対象READMEで確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの手順は、公式の`Asher-1/VLX-Seek-GGML`リポジトリをrecursive cloneし、上記のCUDAビルドを行い、必要なGGUFを`cpp_ggml/models/gguf/`に置いたうえで、`./cpp_ggml/build-cuda/vlx-cli run --device cuda --image-path demo/demo_image.jpg --task detection --text "orange; apple"`を実行するものです。これはモデルカード掲載の手順で、こちらでは実機実行していません。

## 変更履歴

- 2026-12-22: 初回登録

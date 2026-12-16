---
name: "Molmo3-4B-GGUF"
genre: "other"
url: "https://huggingface.co/mu2solutions/Molmo3-4B-GGUF"
model: "mu2solutions/Molmo3-4B-GGUF"
license: "apache-2.0"
downloads: 3008
likes: 0
created: "2026-12-06"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "8GBでの実用可否は未確認。配布ページの測定はCPU（-ngl 0）で行われたと記載されており、投稿の8GB目安は独立に検証されていない。"
type: "model"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ren_ai_coach/status/2132962692574982226"]
fetched_at: "2026-12-16T18:39:56Z"
---

# Molmo3-4B-GGUF

## 出来ること

- 配布者は、llama.cpp向けGGUF変換版として、画像の指示対象の指示、セグメンテーション、深度・3Dボックス・カメラ視野・表面法線などの出力、複数画像・複数ターン・動画入力に対応すると説明しています。動画は実験的機能とされています。量子化別の10例評価ではQ6_Kはpointingで8/10、Q4_K_Mは4/10 picksで、pointing用途には使わないよう記載されています。

## 目的・背景

- Allen Institute for AIのMolmo3-4BをGGUFに変換した配布物です。配布者は、grounding機能を含むllama.cpp向け移植として公開し、上流への取り込みまで専用パッチが必要と説明しています。

## 収録ファイル

- 配布ページ記載では、テキスト重みはF16 8.88GB、Q8_0 4.75GB、Q6_K 3.68GB、Q4_K_M 2.77GB。画像projector（mmproj）はF16 0.89GBで、llama.cpp用パッチも掲載されています。ライセンス欄はApache-2.0です。

## 実行条件

- 配布者の手順では、llama.cppの指定コミット4fc4ec554にパッチを適用し、llama-mtmd-cliをビルドします。画像入力の例はMTMD_GROUNDING=1、--no-mmproj-offload、-ngl 0を使います。既知の制限として、vision encoderのGPU offloadはこの配布に含まれず、projectorはCPUで実行するよう説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、llama.cppをcloneし、git checkout 4fc4ec554、git am /path/to/molmo3-port.patch、cmake -B build -DGGML_NATIVE=ON、cmake --build build -j --target llama-mtmd-cliを実行します。続いてMTMD_GROUNDING=1 build/bin/llama-mtmd-cliにモデルとmmprojを指定し、--image photo.png、-c 4096、-p "Point to the red circle."などを渡します。これは配布ページ掲載の手順であり、この審査では実行していません。

## 変更履歴

- 2026-12-16: 初回登録

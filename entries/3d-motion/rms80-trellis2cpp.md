---
name: "trellis2.cpp"
genre: "3d-motion"
url: "https://github.com/rms80/trellis2cpp"
flags: ["unverified"]
risk_notes: "初期実装であり、画像から3Dへの全パイプラインの完成版ではない。数値精度の検証結果は作者の報告。GPUごとの動作は独立確認していない。"
repo: "rms80/trellis2cpp"
stars: 105
forks: 22
open_issues: 0
size_kb: 134
language: "C++"
created: "2026-06-04"
updated: "2026-06-04"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2133993196665405846"]
fetched_at: "2026-12-23T09:18:18.237930+00:00"
---

# trellis2.cpp

## 出来ること

- DINOv3の条件テンソルを入力し、SS-flow DiTで疎構造潜在表現を生成する。デコーダーは64³の占有ロジット格子を出力し、ss_meshは等値面をOBJに書き出す。READMEによるとggmlがGPUを自動選択し、利用できない場合はCPUにフォールバックする。

## 目的・背景

- TRELLIS.2の画像から3Dへの処理のうち、粗い形状を得るステージ1をC++で扱うための実装。作者はPyTorch参照実装との数値比較結果と検証手順を公開している。

## 依存関係

- ggmlをGitサブモジュールとして使用。ビルドにはCMakeとC++コンパイラが必要。重み変換にはPython、safetensors、torch、numpyが必要。入力の.dinodataはREADME記載のtrellis2-shiv/dump_dinodata.pyで生成する。

## 実行条件

- READMEはCUDA、Metal、VulkanなどのggmlバックエンドとCPUを記載。AppleではMetalが既定で有効。重み変換の既定参照先はmicrosoft/TRELLIS.2-4BのHugging Faceキャッシュ。f16のSS-flow GGUFは約2.6 GB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- サブモジュール込みでcloneし、`cmake -B build -DCMAKE_BUILD_TYPE=Release`、`cmake --build build -j`を実行する。重みを`python convert_ss_flow_to_gguf.py --output ss_flow_dit_f16.gguf --ftype 1`と`python convert_ss_dec_to_gguf.py --output ss_dec_f16.gguf --ftype 1`で変換する。用意した入力に対し、`./build/examples/ss_sample ss_flow_dit_f16.gguf /path/img.dinodata z_s.latent`、続いて`./build/examples/ss_mesh ss_dec_f16.gguf z_s.latent shape.obj --normalize`を実行する。

## 変更履歴

- 2026-12-23: 初回登録

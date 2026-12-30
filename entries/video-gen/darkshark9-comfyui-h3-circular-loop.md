---
name: "ComfyUI-H3-Circular-Loop"
genre: "video-gen"
url: "https://github.com/darkshark9/ComfyUI-H3-Circular-Loop"
flags: ["unverified"]
risk_notes: "対応OS、必要なGPU・VRAM容量、モデルの具体的なライセンス条件は添付READMEからは確認できない。モデルには別途ライセンスがある。"
repo: "darkshark9/ComfyUI-H3-Circular-Loop"
stars: 31
forks: 5
open_issues: 0
size_kb: 96782
language: "Python"
created: "2026-12-27"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 20
commits_90d: 20
commit_cadence: "daily"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/Machinedelusion/status/2138035582160740665"]
fetched_at: "2026-12-30T03:45:33.050919+00:00"
---

# ComfyUI-H3-Circular-Loop

## 出来ること

- MiniMax H3の動画生成ワークフローに、時間を循環させるエンコーダーとデコーダーの2ノードを追加する。READMEによると、動画の終端と始端を隣接フレームとして扱い、音声も映像と同じ時間軸でループさせる。T2V、I2V、Ref2Vの作例を用意している。継ぎ目や音声の品質は入力や設定に左右され、一定のビートでは複数のシードが必要になる場合や、音声が文の途中から始まる場合がある。

## 目的・背景

- READMEは、フレームの位置を表すRoPEの各周期をループ長に合わせて調整し、各生成ステップで円の位置を回す仕組みと説明している。作者は、特定のフレームが常に最初や最後として扱われないようにすることを狙っている。

## 依存関係

- ComfyUIとMiniMax H3のモデル類を使用する。付属のサンプルワークフローにはPower Lora Loaderを提供するrgthree-comfyが必要だが、READMEによるとループノード自体に追加の依存関係はない。モデルには別途ライセンスがある。

## 実行条件

- 作者はComfyUI 0.45.0で作成・テストしており、古いバージョンは未確認としている。サンプルでは用途に応じた21.0 GBの動画生成モデルに加え、15.7 GBのテキストエンコーダー、5.2 GBの動画VAE、0.6 GBの音声VAEを指定している。GPUやVRAMの要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI/custom_nodes内でこのリポジトリをcloneし、ComfyUIを再起動する。
2. 付属ワークフローを使う場合はrgthree-comfyと、用途に対応するREADME記載のモデル類を導入する。
3. example_workflows内のT2V、I2VまたはRef2VのJSONをComfyUIにドラッグする。
4. 既存のH3ワークフローに組み込む場合は、LoRAとsigma shiftの後にCircular Time Encoderを置き、modelをguider、latentをsamplerへ接続する。両方のVAEデコーダーをCircular Time Decoderに置き換え、last_frameは未接続にする。

## 変更履歴

- 2026-12-30: 初回登録

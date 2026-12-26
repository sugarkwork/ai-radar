---
name: "ComfyUI-MiniMax-H3-Turbo"
genre: "video-gen"
url: "https://github.com/Larryvrh/ComfyUI-MiniMax-H3-Turbo"
repo: "Larryvrh/ComfyUI-MiniMax-H3-Turbo"
license: "Apache-2.0"
stars: 648
language: "Python"
created: "2026-08-06"
updated: "2026-08-14"
forks: 52
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6022
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は首尾フレーム入力、外側パネル調整、3通りの利用方法を備えた一体型ワークフローとして説明しているが、対象リポジトリのREADMEは公式t2v/i2vワークフローへ2ノードを追加する方式を案内する。READMEが案内する同梱JSONはt2v用で、投稿文の一体型JSONの内容は確認できない。 投稿文が説明する首尾フレーム入力、外側パネルでの調整、3通りの利用方法、5個のモデルファイルを含む一体型ワークフローは、このリポジトリのREADMEでは確認できない。READMEが案内するのは公式t2v/i2vワークフローに2ノードを追加する方式で、example_workflows内のJSONはt2v用。投稿文記載のJSON配布先の内容・条件も未確認。生成品質・VRAM要件の記述はREADMEにあるが、独立実測は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/octopusaia/status/2123784428053041480"]
fetched_at: "2026-12-26T02:55:16.298784+00:00"
---

# ComfyUI-MiniMax-H3-Turbo

## 出来ること

- MiniMax-H3向けTurbo LoRAノードとTurbo SamplerノードをComfyUIに追加し、公式H3のtext-to-videoおよびimage-to-videoワークフローで使う方法をREADMEが説明する。READMEには同期音声、推奨4〜8 sampling steps、4 stepsで大きく速い動きがある場合のmotion-smear/ghostingに関する作者の説明もある。

## 目的・背景

- READMEによると、MiniMax-H3の動画・音声ストリームは異なるflow schedule（video shift 12、audio shift 3）を使う。最近のComfyUIではModelSamplingAVが対応し、古いビルドでは標準samplerが両ストリームを同一scheduleで進めるため音声が歪む場合があるとして、ComfyUIの対応状況を自動判別するSamplerを提供する。

## 依存関係

- ComfyUI、MiniMax-H3基盤モデル、VAE、text encoder、Turbo LoRA（.safetensors）が必要。LoRAはComfyUI/models/loras/に置く。READMEは利用可能な基盤モデルとしてbf16、int8_convrot、pruned_int8、pruned_fp8を挙げ、公式MiniMax-H3 tutorialを案内する。

## 実行条件

- READMEはBasicSchedulerをsimple、stepsを4以上とし、4〜8 stepsを有用範囲として案内する。幅と高さは32の倍数、24 fps、フレーム数は17·k+5のグリッドに合わせる説明があり、検証範囲は約124〜362 frames。GPUの最低要件は明記されていない。80 GB GPUに関する記述は、bypassモードで最大解像度を使う場合に限るというREADME上の作者説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI-Managerで「MiniMax-H3 Turbo」を検索して導入するか、ComfyUI/custom_nodesで `git clone https://github.com/larryvrh/ComfyUI-MiniMax-H3-Turbo` を実行し、ComfyUIを再起動する。2. Turbo LoRAの.safetensorsをComfyUI/models/loras/へ置き、基盤モデル、VAE、text encoderを公式MiniMax-H3 tutorialに従って用意する。3. 公式MiniMax-H3 t2vまたはi2vワークフローで、モデルローダーとsamplerの間にMiniMax-H3 Turbo LoRAを挿入する。4. SamplerCustomAdvancedへMiniMax-H3 Turbo Samplerを接続し、BasicSchedulerをsimple、stepsを4以上に設定する。READMEはexample_workflows内にt2v用JSONも案内している。

## 変更履歴

- 2026-12-26: 初回登録

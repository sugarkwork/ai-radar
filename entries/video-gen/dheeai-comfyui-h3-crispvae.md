---
name: "ComfyUI-H3-CrispVAE"
genre: "video-gen"
url: "https://github.com/dheeai/ComfyUI-H3-CrispVAE"
repo: "dheeai/ComfyUI-H3-CrispVAE"
license: "GPL-3.0"
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 46
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・VRAM値はRTX 5090、PyTorch 2.13での作者報告で、他GPUは未テスト。重みの利用条件はMiniMax H3 Community License Agreementで一部地域（EU、英国、韓国、米国を含む）が除外されるとREADMEに記載。使用前にライセンス本文の確認が必要。"
stars: 4
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2135665974905024940"]
fetched_at: "2026-12-23T20:17:30.792849+00:00"
---

# ComfyUI-H3-CrispVAE

## 出来ること

- MiniMax-H3の動画潜在表現をデコードするComfyUIノード。INT8またはBF16の重みを選択し、標準VAE Decodeまたは専用CrispVAE Decodeへ接続して使う。動画と音声のネストされた潜在表現では動画部分をデコードし、T=1の静止画にも対応するとREADMEに記載。エンコードと音声には標準VAEを引き続き使う。

## 目的・背景

- 作者は、MiniMax-H3用の高速な動画デコーダーをプレーンなPyTorchのComfyUIノードとして提供している。README記載の計測はRTX 5090、PyTorch BF16、1280×736で、5秒・124フレームが3.55秒／ピークVRAM 5.7 GiB、15秒・362フレームが10.39秒／6.9 GiB。完全な5秒ノード呼び出し（重みのGPU転送とCPUへの戻しを含む）は4.65秒。これらは作者の報告値で、他GPUは未テスト。

## 依存関係

- READMEによると追加依存関係はなく、PyTorchとsafetensorsを使用。Triton、FlashAttention-4、QuACKは不要。

## 実行条件

- ComfyUI用。INT8重み（1.56 GiB）またはBF16重み（3.05 GiB）をComfyUI/models/vae/へ配置する。INT8ファイルは読み込み時にBF16へ展開されるため、READMEでは保存容量とダウンロード量を節約し、VRAMや処理時間は節約しないと説明。コードはGPL-3.0。重みはMiniMax H3 Community License Agreementで、READMEにはEU、英国、韓国、米国など一部地域の除外が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI-Managerの「Install via Git URL」に `https://github.com/dheeai/ComfyUI-H3-CrispVAE` を指定するか、ComfyUI/custom_nodesで `git clone https://github.com/dheeai/ComfyUI-H3-CrispVAE.git` を実行し、ComfyUIを再起動する。
2. INT8またはBF16の重みをComfyUI/models/vae/へ配置する。
3. 公式MiniMax-H3テンプレートを基にした付属ワークフローをテンプレートブラウザーから開くか、JSONをキャンバスへドラッグする。`Load MiniMax-H3 CrispVAE`を追加して重みを選び、VAE出力を標準`VAE Decode`または`MiniMax-H3 CrispVAE Decode`へ接続する。
4. エンコードと音声には標準の`Load VAE`を維持する。標準ローダーはこの重みを読み込めず、タイルデコード設定は無視されるとREADMEに記載。

## 変更履歴

- 2026-12-23: 初回登録

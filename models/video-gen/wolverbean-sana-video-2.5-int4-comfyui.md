---
name: "SANA-Video 2.5 Few-Step INT4 for ComfyUI"
genre: "video-gen"
url: "https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI"
model: "WolverBEan/SANA-Video-2.5-INT4-ComfyUI"
license: "other"
downloads: 0
likes: 15
created: "2026-12-08"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "配布者の記述ではWindows 11・RTX 5060 Ti 16 GBで5秒動画を1回生成したとのこと。これは配布者による機能確認で、独立実測ではない。フル解像度や長尺、他のGPUでの動作、品質比較は未確認。few-stepモデルとMiniMax H3 audio VAEにはMiniMax H3 Community Licenseの条件が適用され、配布ページは地域制限を記載している。個別の利用条件はライセンス本文で要確認。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/toyxyz3/status/2130440846768226559"]
fetched_at: "2026-12-28T22:07:21Z"
---

# SANA-Video 2.5 Few-Step INT4 for ComfyUI

## 出来ること

- テキストから音声付き動画を生成するComfyUI向けのSANA-Video 2.5 few-step INT4変換版。配布ページにはカスタムノードとサンプルworkflowも含まれる。配布者はWindows 11、NVIDIA RTX 5060 Ti 16 GBで768×448、5秒、24 FPS、4 stepsの生成を1回確認したと記載。これは配布者の報告で、独立実測ではない。

## 目的・背景

- 公式SANA-Video 2.5 few-stepモデルをINT4に変換し、ComfyUIで使うための統合を提供する独立・実験的な配布物。公式資料ではSANA-Video 2.5はテキストから動画と同期ステレオ音声を生成し、few-step版は4または8 stepsでサンプリングすると説明されている。

## 収録ファイル

- 配布者の説明では、INT4モデルのshard一式とmanifest、ComfyUIカスタムノードのZIP、SANA25_5s_Test.jsonが提供される。テキストencoder、video VAE、audio VAEの重みはこの配布物に重複収録されず、準備スクリプトが各公式配布元から取得する。

## 実行条件

- 配布者の案内する導入経路はWindows。ComfyUI本体のPython 3.11以降の環境が必要で、専用worker_envを作成しComfyUIのCUDA PyTorchを再利用すると説明。INT4変換モデルは約9.76 GiBだが、これは保存サイズであり、必要VRAMの実測値ではない。公式BF16版のGPUメモリ要件をこのINT4統合版へそのまま適用できない。few-stepモデルとMiniMax H3 audio VAEの利用条件はMiniMax H3 Community Licenseに従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのWindows手順: カスタムノードZIPを展開してComfyUI/custom_nodes/直下に配置し、1_INSTALL.cmdを実行。続けて2_DOWNLOAD_PREQUANTIZED.cmdを実行してINT4重み、encoder、VAEを準備し、完了メッセージを確認する。ComfyUIを起動してSANA25_5s_Test.jsonを読み込み、workflowを実行する。配布者の初回確認設定は768×448、5秒、4 steps、seed 42、24 FPS。VRAM不足時の回避策として512×288、5秒、4 stepsが案内されている。

## 変更履歴

- 2026-12-28: 初回登録

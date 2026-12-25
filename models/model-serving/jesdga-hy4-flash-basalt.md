---
name: "Hy4-flash-NVFP4 for Basalt"
genre: "model-serving"
url: "https://huggingface.co/jesdga/Hy4-flash-Basalt"
model: "jesdga/Hy4-flash-Basalt"
license: "other"
flags: ["unverified"]
risk_notes: "速度と検索成功は開発者の測定報告。1,015,207トークンの検索成功は入力中央の情報を使った例で、長文全般の精度は未確認。最低必要RAM量は構成・コンテキスト長に依存し、固定値は不明。"
downloads: 333468
likes: 22
created: "2026-11-19"
updated: "2026-12-18"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123550991853523200"]
fetched_at: "2026-12-25T06:48:28Z"
---

# Hy4-flash-NVFP4 for Basalt

## 出来ること

- Tencent Hy4-flashの重みをBasalt向けに量子化・再梱包したモデル。配布元とBasalt 0.5.0のリリースでは、チャット、ツール呼び出し、画像入力、最大1,048,576トークンのコンテキストへの対応を説明している。OpenAI・Anthropic互換APIはBasalt側の機能。Hy4-flashの動画入力は非対応。

## 目的・背景

- Blackwell GPUとシステムRAMにMoEの専門家を分散してローカル推論するための配布物。開発者はRTX 5090（400 W）＋RTX 5060 Ti（180 W）で文章83.8 tok/s、チャット92.2 tok/s、入力処理3,454 tok/sを報告。DFly2有効時の測定。1,015,207トークンの入力を486秒で読み込み、中央に置いた情報を検索できたと報告している。

## 収録ファイル

- Hy4-flash-NVFP4.basalt（約159 GB）。ルーティング対象の専門家はNVFP4、Engram表はE4M3、主要なその他の射影はQ8_0。画像エンコーダー、トークナイザー、DFly2ドラフターを同梱。Tencent公式配布ではなく第三者による変換版。

## 実行条件

- Basalt 0.5.0以降。主GPUはNVIDIA Blackwell（sm_120）、CUDA 13。Linux x86-64（AVX2）またはWindows 10 1903以降のx64。専門家を収容する十分なRAMが必要。第2 GPUは任意。モデルはTencent Hy License 1.0、推論エンジンはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Basaltの公式手順でエンジンを用意し、`hf download jesdga/Hy4-flash-Basalt Hy4-flash-NVFP4.basalt --local-dir models` で取得。`bin/basalt serve models/Hy4-flash-NVFP4.basalt --vision dynamic` で起動する。必要に応じて `--gpu 0,1`、`--max-context N`、`--kv fp8` を指定する。

## 変更履歴

- 2026-12-25: 初回登録

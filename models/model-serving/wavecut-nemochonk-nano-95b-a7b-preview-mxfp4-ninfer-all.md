---
name: "NemoChonk Nano 95B-A7B Preview MXFP4 for NInfer-all"
genre: "model-serving"
url: "https://huggingface.co/WaveCut/NemoChonk-Nano-95B-A7B-Preview-MXFP4-NInfer-all"
model: "WaveCut/NemoChonk-Nano-95B-A7B-Preview-MXFP4-NInfer-all"
license: "other"
flags: ["unverified"]
risk_notes: "カードのテスト結果と速度値は配布者による報告で、独立実測や他エンジンとの同等性、ベンチマークスコアを示すものではありません。NInferでは1Mトークンの全コンテキスト長が未検証です。商用利用前にMistral 5 Ecosystem Open-Weight Licenseの条件を確認してください。"
downloads: 156402
likes: 17
created: "2026-12-17"
updated: "2026-12-18"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2134240330614788303"]
fetched_at: "2026-12-21T23:05:32Z"
---

# NemoChonk Nano 95B-A7B Preview MXFP4 for NInfer-all

## 出来ること

- MistralとNVIDIAが共同事前学習したMistral 5 Nano PreviewのNInfer v4変換版です。モデルカードは画像入力、ツール呼び出し、構造化出力、MTPによる投機的デコードを説明しています。動画入力には対応しません。画像入力には `--vision --vision-residency resident` とメッセージファイルが必要です。

## 目的・背景

- 元のMXFP4ルーティング済みエキスパートを保持し、NInfer向けにパック済みニブルの順序を変換したモデルです。カード記載の規模は95.2Bパラメータ、トークン当たり6.7Bです。

## 収録ファイル

- NInfer v4形式のモデルファイルは57.79 GiB。カードによるとTekken v15、Pixtral画像エンコーダ、出力行列のQ4_0コピーを含むMTPドラフター、mistral-common v15のツール呼び出し・応答形式を使うチャットテンプレートを含みます。

## 実行条件

- NInfer-all 2026-12-18.7以降が必要です。LinuxまたはWindows向けビルド、または `ghcr.io/iamwavecut/ninfer-all` Dockerイメージが案内されています。ホスト常駐エキスパート利用時、GPUには約6.3 GiBの固定テキスト重み、システムRAMには44.6 GiBのルーティング済みエキスパートを保持し、OS・活性化・KVキャッシュ等の追加領域が必要です。RAMが少ない場合は高速なローカルSSDと `--expert-residency disk` を使う方法が案内されています。全エキスパートをGPUに載せる場合、テキスト重みは52.4 GiBです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 取得例: `hf download WaveCut/NemoChonk-Nano-95B-A7B-Preview-MXFP4-NInfer-all NemoChonk-Nano-95B-A7B-Preview-MXFP4-ninferall-v4.ninfer --local-dir models`。実行例: `model=models/NemoChonk-Nano-95B-A7B-Preview-MXFP4-ninferall-v4.ninfer; ninfer "$model" --expert-residency host --max-context 512 --reasoning-effort low --temperature 0 --max-new 80 --prompt 'What is the capital of France? Reply with only the city name.'`。いずれもモデルカード記載の例です。

## 変更履歴

- 2026-12-22: 初回登録

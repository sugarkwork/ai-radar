---
name: "dflow_2b"
genre: "image-gen"
url: "https://huggingface.co/data-archetype/dflow_2b"
model: "data-archetype/dflow_2b"
license: "apache-2.0"
downloads: 894
likes: 50
created: "2026-11-18"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "投稿本文の「約7 GB VRAM・RTX 4090で約10秒」は現行READMEの約9 GB・約13秒と一致しない。現行マニュアルには別条件の計測値（50ステップ、832×1216、コンパイル済みbf16で約12.5秒、ピーク約8.4 GB）も記載されている。数値は作者側の報告で、独立実測ではない。投稿本文のModelGo Attribution-NonCommercial 2.0という説明も現行資料と異なり、READMEでは重み・dflow・文書はApache-2.0、ComfyUIノードはGPL-3.0、テキストエンコーダはGemma利用規約、dinac3_96は別リポジトリのライセンスとされる。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125269464937800158"]
fetched_at: "2026-12-28T04:50:00Z"
---

# dflow_2b

## 出来ること

- 通常の文章プロンプトとJSONレイアウトプロンプトから画像を生成する。JSONでは画像全体の説明、要素ごとの説明・バウンディングボックス・色パレット、画像内に描く文字列を指定できる。引用符で囲んだ文字列は文字単位で処理するとREADMEにあるが、文字の正確な描画を保証するものではなく、小さい文字や長文は不安定とされる。ComfyUIノードとPython推論パッケージを収録。

## 目的・背景

- Data Archetypeによる実験的なテキスト画像生成モデル。作者の技術レポートは、denoiserをflow matchingで学習し、写真と古典美術を主な学習対象としたと説明している。文章条件付けにはT5Gemma 2の一部を使い、画像潜在表現には別配布のdinac3_96を使う。作者の説明では、生成品質はプロンプトやseedで変動し、手や人体、写真・古典美術から離れたスタイルに弱点がある。

## 収録ファイル

- 公式READMEによると、model.safetensors（denoiser）、任意のint8推論用model_int8.safetensors、T5Gemma 2由来のtext_encoder、Python推論パッケージdflow、ComfyUIノード、サンプルworkflowを収録。dinac3_96 autoencoderはこのリポジトリには含まれず、初回ロード時に別途取得される。

## 実行条件

- 公式README・マニュアル記載の条件はPython 3.12以降。NVIDIA GPUではbfloat16対応、CUDA対応のPyTorch 2.13以降が必要で、READMEは約9 GBの空きVRAMを案内。Apple SiliconではPyTorch 2.14以降、メモリ16 GB以上を推奨。WindowsのNVIDIA環境でtorch.compileを使う場合はtriton-windowsが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUIではリポジトリをcustom_nodes内へ取得し、同梱requirements.txtをComfyUIのPython環境にインストールして再起動する。例: `hf download data-archetype/dflow_2b --local-dir dflow_2b --exclude "assets/*"`、続けて `pip install -r dflow_2b/requirements.txt`。Pythonから使う場合は取得したフォルダに `pip install -e dflow_2b` を行い、`DFlowPipeline.from_pretrained(...)` と `GenerationSettings(...)` で生成する。詳細な設定・JSONレイアウト例は公式マニュアルを参照。

## 変更履歴

- 2026-12-28: 初回登録

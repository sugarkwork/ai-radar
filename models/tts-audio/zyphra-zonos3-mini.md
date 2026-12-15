---
name: "Zyphra/ZONOS3-Mini"
genre: "tts-audio"
url: "https://huggingface.co/Zyphra/ZONOS3-Mini"
model: "Zyphra/ZONOS3-Mini"
license: "apache-2.0"
downloads: 410413
likes: 498
created: "2026-11-09"
updated: "2026-11-17"
flags: ["unverified"]
risk_notes: "ライセンス表記に資料間の差がある。Hugging Faceモデルカードはモデル重みをApache 2.0とする一方、公式GitHub READMEはZONOS3をMITと記載している。対象や適用範囲を確定できないため、重みとリポジトリのライセンスを区別して確認すること。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120820658787541072"]
fetched_at: "2026-12-15T07:48:55.279962+00:00"
---

# Zyphra/ZONOS3-Mini

## 出来ること

- テキストからの音声合成、音声サンプルまたは話者埋め込みを使った声のクローン、年齢・アクセント・声質・感情・話速・発話スタイルの制御を提供するとモデルカードは説明しています。カードでは43言語対応を掲げ、日本語を含めています。これらは配布元の説明であり、ここでは出力品質やリアルタイム性能を独立測定していません。

## 目的・背景

- Zyphraが公開するコンパクトな多言語TTSモデル。公式READMEによれば、推論ランタイムは同じHTTP APIとVoice Studioを提供するCUDA、Apple Silicon向けMLX、CPU/CUDA/Metal/Vulkan向けggml、WebGPUブラウザーの各バックエンドを備えます。

## 収録ファイル

- Hugging FaceのモデルカードにはPyTorch重み、GGUF、WebGPU用ファイルが掲載されています。モデルカードは重みをApache 2.0としており、公式GitHub READMEはリポジトリのZONOS3をMITと記載しています。ライセンス表記の適用範囲は資料間で確定できません。

## 実行条件

- 公式README記載の構成例では、Linux x86_64のNVIDIA GPUにCUDAサーバー、Apple Silicon MacにMLX、CPU/CUDA/Metal/Vulkan環境にggml、WebGPU対応ブラウザーにブラウザー内サーバーを使用します。PythonサーバーではPython 3.12を固定したuv環境が前提です。Hugging FaceカードにはWebGPUブラウザーの初回アクセス時にモデルをダウンロードする説明があります。記載された環境条件に基づく情報で、実用性と再現性は未確認です。

対応言語: モデルカード記載の43言語：英語、フランス語、スペイン語、ドイツ語、イタリア語、ポルトガル語、オランダ語、ギリシャ語、スウェーデン語、デンマーク語、ノルウェー語、フィンランド語、ポーランド語、チェコ語、スロバキア語、ハンガリー語、ルーマニア語、ブルガリア語、ロシア語、ウクライナ語、トルコ語、アラビア語、ヘブライ語、ジョージア語、中国語（普通話）、日本語、韓国語、ベトナム語、インドネシア語、マレー語、タイ語、タガログ語、ヒンディー語、ベンガル語、タミル語、テルグ語、マラーティー語、グジャラート語、カンナダ語、マラヤーラム語、パンジャーブ語、オディア語、ウルドゥー語。（出典: https://huggingface.co/Zyphra/ZONOS3-Mini）
日本語対応: モデルカードは日本語を含む43言語に対応すると記載。音声合成の出力言語としての記載であり、個別の品質は独立検証していない。（出典: https://huggingface.co/Zyphra/ZONOS3-Mini）

## 使い方

- 公式モデルカードのローカル実行例は、llama.cppをmacOS/Linuxでは`curl -LsSf https://llama.app/install.sh | sh`、Windowsでは`winget install llama.cpp`で導入し、`llama serve -hf Zyphra/ZONOS3-Mini`でサーバーを起動、または`llama cli -hf Zyphra/ZONOS3-Mini`でCLI推論する手順です。Python例では`Zonos.from_pretrained("Zyphra/ZONOS3-Mini", device="cuda")`でモデルを読み込み、参照音声から話者埋め込みを作って音声を生成します。これらは公式資料に記載された手順であり、実行確認済みではありません。

## 変更履歴

- 2026-12-15: 初回登録

---
name: "Fish Audio Realtime1-Mini-ATD"
genre: "tts-audio"
url: "https://huggingface.co/fishaudio/realtime1-mini-atd"
model: "fishaudio/realtime1-mini-atd"
license: "other"
downloads: 2916
likes: 350
created: "2026-12-11"
updated: "2026-12-25"
flags: []
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2133427730372850076"]
fetched_at: "2026-12-25T07:46:45Z"
---

# Fish Audio Realtime1-Mini-ATD

## 出来ること

- 16 kHzのユーザー音声とアシスタントの再生状態を入力し、320 msごとに発話状態・ターンイベントの8クラスの確率を出力する。割り込み、相づち、発話終了候補、発話再開、確定した終了を区別し、音声エージェントの応答制御に利用できる。音声合成や回答生成には別のモデルが必要。

## 目的・背景

- 音声エージェントが短い間を待ち、相づちで不要に再生を停止せず、発話終了候補で回答を先行準備するためのターン検出器。著者の技術報告では、NVIDIA H200上の独自配信エンジンで単一セッションのチャンク処理時間中央値7.5 ms、640同時セッションの10分間負荷試験でp99 53.3 msと報告している。これは事前計算したlog-mel入力を使ったループバック測定で、320 msの入力区間や音声エージェント全体の応答時間を含む値ではない。公開Python実装で同じ速度が得られることを示す測定ではない。出典 https://arxiv.org/html/2612.21921v1

## 収録ファイル

- BF16のSafetensors重み2分割、設定・トークナイザー、音声エンコーダーとモデル定義、streaming_engine.py、decode_chain.py、quickstart.py、requirements.txt、examples、LICENSE、NOTICE、SHA256SUMS。モデルカードでは約4.86Bパラメータと記載。

## 実行条件

- 公式カードの要件はPython 3.10以上、BF16対応CUDA GPU。単一モデルのBF16割り当ては約9.3 GiB VRAM、著者の動作確認機はNVIDIA H200。PyTorch SDPAを利用でき、flash-attn、flash-linear-attention、causal-conv1dは任意。requirements.txtにはtorch・torchaudio 2.6以上、transformers 5.14以上5.20未満、safetensors、numpy、soundfile、scipyを指定。入力はピーク正規化しない16 kHzモノラルfloat32 PCM（-1～1）。AutoModelでの読み込みはtrust_remote_code=Trueを使用する。OS別の対応条件は不明。

対応言語: ターン検出について、中国語、英語、フランス語、ドイツ語、イタリア語、日本語、韓国語、ポルトガル語、ロシア語、スペイン語を著者が評価。文字起こし・音声合成の対応言語を示すものではない。（出典: https://arxiv.org/html/2612.21921v1）
日本語対応: 日本語音声のターン検出を著者が評価済み。終了90.8%、終了候補89.1%、再開74.4%、ターン取得82.2%、相づち84.4%のイベントF1を報告。（出典: https://arxiv.org/html/2612.21921v1）

## 使い方

- 公式カードでは `hf download fishaudio/realtime1-mini-atd --local-dir ./realtime1-mini-atd` で取得し、ディレクトリに移動して `pip install -r requirements.txt` を実行する。付属音声の確認例は `python quickstart.py --wav examples/sample_speech.wav --preroll-chunks 4 --verify-fixture examples/reference_chunks_preroll4.jsonl --out predictions.jsonl`。ストリーミングではAtdStreamingEngineを初期化してwarmup後、音声とplaying状態をstepに渡す。カードの推奨動作では終了候補で下書きを開始し、再開時は破棄、終了確定時に再生する。

## 変更履歴

- 2026-12-25: 初回登録

---
name: "Hojo-TTS-Light V2"
genre: "tts-audio"
url: "https://huggingface.co/HojoAI/Hojo-TTS-Light-V2"
model: "HojoAI/Hojo-TTS-Light-V2"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "README内の一部Hugging Faceリンクは旧モデル名を指すため、指定のHojoAI/Hojo-TTS-Light-V2を使用する。モデルカードは参照音声の文字起こしも案内するが、公開CLIには独立した文字起こし引数がない。11.9msは著者報告のRTX 4090での値で、一般環境での保証はない。Windows対応は確認できない。"
downloads: 318
likes: 6
created: "2026-12-11"
updated: "2026-12-21"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133519099221196846"]
fetched_at: "2026-12-25T05:24:01Z"
---

# Hojo-TTS-Light V2

## 出来ること

- 参照話者の音声と新しいテキストから、話者ごとの追加学習なしで音声を生成する。ストリーミング推論では音声チャンクを順次取得できる。出力は24kHz。音声の複製には話者の許可を得て、合成音声が実録と誤認される場面では明示する。

## 目的・背景

- 音声エージェントやナレーションの研究・試作向け。因果言語モデル、flow-matching拡散ヘッド、停止判定、音響コーデックを組み合わせる。著者はStop-Aware RLで末尾の余分な発話や欠落を抑えることを狙っている。報告値はSeed-ENでWER 1.85%、Seed-ZHでCER 1.19%。RTX 4090で初回音声11.9ms、RTF 0.032、Intel Xeonで105.1ms、RTF 0.71と報告。長文や急な韻律変化は難しい場合がある。

## 収録ファイル

- 配布ページにはconfig.json、export_meta.json、cuda、onnx、tokenizerがある。CUDA側にはaudio_vae、dit、llm、ONNX側には音響デコーダー、DiT、Qwenの推論グラフを収録。公式コードはhttps://github.com/HojoAI/Hojo-TTS-Light-V2 。

## 実行条件

- 公式requirements.txtはPython 3.10の環境作成例、PyTorch・torchaudio 2.7.1のCUDAまたはCPU版、onnxruntime、soundfile等を案内。Ubuntu/Debianではlibsndfile1の案内がある。CUDA用infer.pyはCUDAを使用し、CPU用はonnx/infer.pyでONNX Runtimeを利用する。CPU用CLIの拡散ステップは1のみ、CUDA用は1・2・4を指定可能。

対応言語: モデルカードで音声合成対象として英語と中国語（普通話）を明記。（出典: https://huggingface.co/HojoAI/Hojo-TTS-Light-V2）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式V2リポジトリを取得し、requirements.txtに従って環境を構築する。Hugging Faceから指定のV2モデルをローカルに配置し、許可済みの参照音声を用意する。CUDAではリポジトリ直下のpython infer.py、CPUではonnxディレクトリのpython infer.pyを使い、--hf_model にモデルのディレクトリ、--text に読み上げ文、--reference_audio に参照音声、--output_path に出力先を指定する。--perf_log で遅延等を確認できる。同じ参照音声で数字や時刻を含む短文を複数生成し、声の一致、発音、末尾の停止を聞き比べる。

## 変更履歴

- 2026-12-25: 初回登録

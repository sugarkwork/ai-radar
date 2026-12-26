---
name: "ACE Music V1 Flash · GGUF (audio.cpp)"
genre: "tts-audio"
url: "https://huggingface.co/audio-cpp/ACE-Music-V1-Flash-GGUF"
model: "audio-cpp/ACE-Music-V1-Flash-GGUF"
license: "other"
downloads: 193597
likes: 37
created: "2026-12-11"
updated: "2026-12-17"
flags: ["unverified"]
risk_notes: "配布者の記載では、重みと変換物はApache-2.0ではなくACE Music v1 Flash Community License Agreementの対象で、表示義務や商用利用・音楽生成サービスに関する条件がある。利用前に同意書とNOTICEを確認すること。Q4_0ファイルはカード上でアップロード保留とされている。カード記載の性能・音質・歌詞再現に関する測定は独立検証されていない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2132271712041656481"]
fetched_at: "2026-12-26T20:57:23Z"
---

# ACE Music V1 Flash · GGUF (audio.cpp)

## 出来ること

- 音楽の説明文を入力し、任意で歌詞を与えて音楽・歌声を生成するaudio.cpp向けGGUFパッケージ。カードでは48 kHzステレオ出力、オフラインおよびストリーミング生成に対応すると説明されている。各ファイルに言語モデル、loop state、テキストエンコーダー、拡散トランスフォーマー、波形デコーダー、tokenizer、歌詞言語分類器を含むと記載。

## 目的・背景

- ACE Music v1 Flashをaudio.cpp上でネイティブに実行するための自己完結型GGUF変換物。カード作者は、別途Python推論プロセスやVAEのダウンロードを必要としない構成としている。

## 収録ファイル

- カード記載の配布サイズはQ8_0 6.77 GB、F16 10.30 GB、Q4_0 4.89 GB。Q8_0が既定。カードではQ4_0は準備済みだがアップロード保留とされており、公開ファイルとして利用可能かは確認が必要。

## 実行条件

- audio.cppをソースからビルドし、audiocpp_cliで実行する。カードの例はCUDAバックエンドと8スレッドを使用する。cuDNNデコーダーを使う場合はcuDNN有効のソースビルドが必要で、公式prebuiltには含まれないと記載。パッケージのダウンロードサイズは必要RAM/VRAM量ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カードの例では、`build/debug/bin/audiocpp_cli --task gen --family ace_music --model ace-music-v1-flash-q8_0.gguf --backend cuda --threads 8 --text "音楽の説明" --request-option duration_sec=30 --seed 42 --out piano.wav --log` の形で生成する。歌詞を与える場合は `--request-option "lyrics=$lyrics"` を追加する。`--mode streaming`で逐次生成を指定できる。Q8_0でVRAM使用量を抑える設定として `--session-option mem_saver=true` が記載され、テキストエンコーダーをCPUに置き、デコーダーを64潜在フレーム単位で処理する。

## 変更履歴

- 2026-12-26: 初回登録

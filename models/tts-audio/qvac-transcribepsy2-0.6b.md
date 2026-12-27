---
name: "QVAC TranscribePsy2-0.6B"
genre: "tts-audio"
url: "https://huggingface.co/qvac/TranscribePsy2-0.6B"
model: "qvac/TranscribePsy2-0.6B"
license: "apache-2.0"
downloads: 1384
likes: 18
created: "2026-12-01"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "配布者のモデルカードによると、対応言語は記載された25言語のみで、日本語は含まれない。処理はバッチ方式でストリーミングには対応せず、clean modeは文字列を編集するため既定のオフ設定が推奨されている。ベンチマーク比較は配布者が2026-12-02時点のLeaderboardデータで準備・内部確認したものと記載され、Leaderboardへの提出は進行中。実運用の性能や独立した再現性は確認していない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2131162258776752322"]
fetched_at: "2026-12-27T22:51:53Z"
---

# QVAC TranscribePsy2-0.6B

## 出来ること

- ブルガリア語、クロアチア語、チェコ語、デンマーク語、オランダ語、英語、エストニア語、フィンランド語、フランス語、ドイツ語、ギリシャ語、ハンガリー語、イタリア語、ラトビア語、リトアニア語、マルタ語、ポーランド語、ポルトガル語、ルーマニア語、ロシア語、スロバキア語、スロベニア語、スペイン語、スウェーデン語、ウクライナ語の音声を文字起こしする。NeMo形式はGPU向け、GGUF版はCPUやスマートフォン向けとして案内されている。配布者はOpen ASR Leaderboardの25テストセットで同サイズのParakeet-TDT-0.6B-v3より誤りが少なかったと報告している。

## 目的・背景

- Tether AI ResearchによるQVAC Psyシリーズの多言語音声認識モデル。配布者は端末上でのオフライン文字起こしを用途として挙げている。

## 収録ファイル

- モデルカードには2.62 GBのNeMoチェックポイント、ロード用の`transcribepsy2.py`、Open ASR Leaderboard評価用スクリプトが記載されている。別リポジトリとして25言語対応のGGUFビルドも案内されている。

## 実行条件

- モデルカード記載のNeMo利用では`nemo_toolkit[asr]`が必要（2.7.2でテストと記載）で、入力音声は16 kHzモノラル。モデルカードにある推論コードは`transcribepsy2.py`経由でチェックポイントをロードする。GGUF版の実行には対応するqvac-fabric-speech.cpp系ランタイムが案内されている。

対応言語: 音声認識入力: ブルガリア語、クロアチア語、チェコ語、デンマーク語、オランダ語、英語、エストニア語、フィンランド語、フランス語、ドイツ語、ギリシャ語、ハンガリー語、イタリア語、ラトビア語、リトアニア語、マルタ語、ポーランド語、ポルトガル語、ルーマニア語、ロシア語、スロバキア語、スロベニア語、スペイン語、スウェーデン語、ウクライナ語。（出典: https://huggingface.co/qvac/TranscribePsy2-0.6B）
日本語対応: 音声認識入力はモデルカード記載の25言語に限定され、その一覧に日本語は含まれない。モデルカードは一覧外の言語を非対応と明記。（出典: https://huggingface.co/qvac/TranscribePsy2-0.6B）

## 使い方

- モデルカードの例では、`hf download qvac/TranscribePsy2-0.6B --local-dir TranscribePsy2-0.6B`で取得し、`transcribepsy2.load("TranscribePsy2-0.6B.nemo")`でロードして`model.transcribe(["audio.wav"])`を実行する。clean modeは既定でオフ。反復語やフィラーを除いた編集済みテキストが必要な場合に`clean_mode=True`で有効にする例が載っている。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU"
genre: "article"
url: "https://huggingface.co/blog/qvac/transcribepsy2"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "精度・速度の比較は記事内の説明によるもので、記事では2026-12-02時点のOpen ASR Leaderboardに対する内部レビュー済みとされ、後日の変更を反映しない。また、leaderboardへの提出は進行中と記載されている。記事に掲載された手順の実用性・再現性は独立確認していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/andresvilarino/status/2131426285494620507"]
fetched_at: "2026-12-27T16:15:29.544160+00:00"
---

# QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU

## テーマ

- Tether AI Researchによる多言語音声認識モデルTranscribePsy2の紹介と、NeMo、TensorRT、GGUFを使った実行方法。

## 著者の主張

- 著者は、0.6Bモデルが25言語、250M-EU-subモデルが8言語を扱い、GPUやスマートフォン・ノートPCで実行できると説明している。記事にはNeMoからのモデル読み込みコード、0.6Bモデルの逐語モードとclean modeの指定例、TensorRT向けfast-gpu-asr、GGUF向けqvac-fabric-speech.cppの実行経路が掲載されている。clean modeは既定で無効で、反復語やフィラーを除いた編集済みテキスト向けと説明される。

## 裏取り・注意点

- 記事本文に公開日として2026-12-10と表示。0.6Bモデルの対応言語はブルガリア語、クロアチア語、チェコ語、デンマーク語、オランダ語、英語、エストニア語、フィンランド語、フランス語、ドイツ語、ギリシャ語、ハンガリー語、イタリア語、ラトビア語、リトアニア語、マルタ語、ポーランド語、ポルトガル語、ルーマニア語、ロシア語、スロバキア語、スロベニア語、スペイン語、スウェーデン語、ウクライナ語。250M-EU-subはオランダ語、英語、フランス語、ドイツ語、イタリア語、ポーランド語、ポルトガル語、スペイン語。記事は対応リスト外の言語を非対応とし、バッチ処理でストリーミングではないこと、clean modeは正確な記録が必要な用途では有効にしないことを記載。日本語は対応言語リストに含まれない。性能値は著者による報告で、記事記載の評価条件・日付に限られる。

対応言語: 音声認識入力: TranscribePsy2-0.6Bは25言語（ブルガリア語、クロアチア語、チェコ語、デンマーク語、オランダ語、英語、エストニア語、フィンランド語、フランス語、ドイツ語、ギリシャ語、ハンガリー語、イタリア語、ラトビア語、リトアニア語、マルタ語、ポーランド語、ポルトガル語、ルーマニア語、ロシア語、スロバキア語、スロベニア語、スペイン語、スウェーデン語、ウクライナ語）。TranscribePsy2-250M-EU-subは8言語（オランダ語、英語、フランス語、ドイツ語、イタリア語、ポーランド語、ポルトガル語、スペイン語）。（出典: https://huggingface.co/blog/qvac/transcribepsy2）
日本語対応: 記事に列挙された両モデルの音声認識入力言語に日本語は含まれず、記事はリスト外言語を非対応としている。（出典: https://huggingface.co/blog/qvac/transcribepsy2）

## 出典

- 記事本文および手順・言語・制約の記載: https://huggingface.co/blog/qvac/transcribepsy2

## 変更履歴

- 2026-12-27: 初回登録

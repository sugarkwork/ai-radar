---
name: "NVIDIA Nemotron 3.5 Bolt 74B-A9B GGUF（Unsloth量子化版）"
genre: "model-serving"
url: "https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-GGUF"
model: "unsloth/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "実機での動作・性能は独立検証していない。投稿者は24GB RAMで動くと述べるが、UnslothのガイドはIQ2_XXSの重みサイズ22GB、短いコンテキストでRAMまたはユニファイドメモリ約32GB（24～32GB）を目安とし、コンテキストやランタイムにより変動すると説明している。必要メモリは実行環境・設定に依存する。"
downloads: 63334
likes: 108
created: "2026-10-14"
updated: "2026-10-16"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/UnslothAI/status/2110753351545843811"]
fetched_at: "2026-12-15T08:24:43.910631+00:00"
---

# NVIDIA Nemotron 3.5 Bolt 74B-A9B GGUF（Unsloth量子化版）

## 出来ること

- 配布ページは74B総パラメータ・9Bアクティブの視覚言語モデルとして紹介し、テキスト・画像・動画入力とテキスト出力、ツール呼び出しを記載している。Unslothのガイドにはllama.cppでGGUFを使い、テキスト、画像、動画を扱う手順がある。これらは提供者の説明であり、独立した性能測定ではない。

## 目的・背景

- NVIDIAのNemotron 3.5 Super VLを圧縮したBolt 74B-A9BのUnsloth GGUF配布物。対象配布ページには量子化ファイルが複数あり、Unslothガイドの例はIQ2_XXS（ダウンロードサイズ22GB）。

## 収録ファイル

- 配布ページには複数の量子化GGUFが掲載される。Unslothのllama.cpp手順では `*IQ2_XXS*.gguf` と画像・動画向けの `*mmproj*.gguf` を取得する。分割GGUFの場合は全シャードを同じ場所に置き、最初のシャードを指定する。

## 実行条件

- Unslothガイドは74B-A9B IQ2_XXSについて、短いコンテキストではRAMまたはユニファイドメモリ約32GB、目安24～32GBと記載。コンテキストやランタイムで変動し、画像・動画処理とビジョンプロジェクターには追加メモリが必要。GPUなし・CPU実行ではCUDAを無効化でき、Apple MacではMetalが有効になるとガイドにある。動画にはPATH上のffmpegとffprobeが必要。投稿の24GB RAMで動作という記述は投稿者の主張。

対応言語: モデルカード記載の対応言語は英語、フランス語、スペイン語、イタリア語、ドイツ語、日本語、ヒンディー語、韓国語、ブラジルポルトガル語、中国語。（出典: https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-GGUF）
日本語対応: モデルカードは日本語を対応言語の一つとして列挙している。GGUF量子化版での日本語品質を独立評価したものではない。（出典: https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-GGUF）

## 使い方

- Unsloth公式ガイドのllama.cpp手順概要：llama.cppをビルドし、Python仮想環境でhuggingface_hubを導入して、`hf download unsloth/NVIDIA-Nemotron-3.5-Bolt-74B-A9B-GGUF --local-dir models/nemotron-bolt --include "*IQ2_XXS*.gguf" "*mmproj*.gguf"` を実行。取得したモデルとmmprojのパスを設定し、テキストではllama-cli、画像ではllama-mtmd-cliに `--model`、`--mmproj`、`--image`、`--prompt` を指定する。動画はllama-mtmd-cli内で `/video /path/to/video.mp4` を入力する。ガイドでは最大2分のMP4、1080pは最大1 FPS/128フレーム、720pは最大2 FPS/256フレームとしている。手順はガイド記載の内容であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録

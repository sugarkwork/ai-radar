---
name: "drama3-expressive-medium-GGUF"
genre: "tts-audio"
url: "https://huggingface.co/pentacoxian-dev/drama3-expressive-medium-GGUF"
model: "pentacoxian-dev/drama3-expressive-medium-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "投稿者はこのモデルで動画ナレーションを生成したと述べているが、その動画での使用実績はモデルカードから確認できない。投稿内のWSPに関する説明・効果も、このモデルカードでは裏付けられていない。"
downloads: 600
likes: 2
created: "2026-10-26"
updated: "2026-10-26"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Iamwonderingif/status/2130388427439026558"]
fetched_at: "2026-12-15T07:30:34.047968+00:00"
---

# drama3-expressive-medium-GGUF

## 出来ること

- モデルカードでは、日本語・英語の音声合成、約10〜30秒の参照音声によるゼロショット音声クローニング、参照音声なしでの音声生成を案内している。行頭および文中に角括弧で演技指示を置く形式を説明し、日本語の文章でも指示文は英語で書くよう案内している。これらはモデルカード上の説明であり、動作を独立に検証した結果ではない。

## 目的・背景

- 作者は、元のDrama 3が行頭の演技指示には従う一方、文中の指示を反映しにくいとして、この派生モデルを文中の演技指示に合わせて調整したと説明している。作者の評価では文中の指示への追従が改善した一方、指示が常に反映されるわけではなく、長い間や発話冒頭が大きな音量になりやすいなどの制限も記載されている。

## 収録ファイル

- モデルカードが主要ファイルとして記載するのは `drama3-expressive-medium-IQ4_XS.gguf`（20.97 GiB）。カードには任意の audio.cpp 用パッチ、`silence_codes.json`、後処理用スクリプトの説明もある。ページ表示のリポジトリ容量は22.5 GB。

## 実行条件

- モデルカードは、CUDA対応のaudio.cpp（コミット `71f42b84` 以降）または `torch/` のスタンドアロンPyTorch実装を案内している。audio.cppではLinux向けCUDAビルド手順を掲載。PyTorch手順はLinux x86_64とCUDAを条件とし、RTX 4090で23.1 GiBのVRAMを記載する。CPU推論、ストリーミング出力、複数GPUはPyTorch実装で非対応とされる。任意パッチなしでは24 GBカードのオフライン生成に制約がある。

対応言語: 音声合成の対応言語は日本語と英語。モデルカードは両言語の音声例を掲載し、演技指示はどちらの言語の文章でも英語で書くよう案内している。（出典: https://huggingface.co/pentacoxian-dev/drama3-expressive-medium-GGUF）
日本語対応: 日本語音声合成に対応するとモデルカードに記載。演技指示は日本語文に対しても英語で書く条件がある。（出典: https://huggingface.co/pentacoxian-dev/drama3-expressive-medium-GGUF）

## 使い方

- モデルカードのaudio.cpp手順は、audio.cppを取得してコミット `71f42b84` に切り替え、必要なら任意パッチを適用してCUDAビルドする。音声参照、文章、サンプリング設定を含む `requests.json` を用意し、`audiocpp_cli` にモデルファイル、リクエストファイル、出力先を渡して実行する例がある。例では `--task clon`、`--family fish_drama3`、`--backend cuda`、`--mode offline`、`temperature=0.7`、`top_k=30`、`top_p=0.7` を指定する。24 GBカードで約30秒の参照音声を扱う設定や、パッチなしの場合のストリーミング利用も記載されている。実行例の詳細はモデルカードを参照。

## 変更履歴

- 2026-12-15: 初回登録

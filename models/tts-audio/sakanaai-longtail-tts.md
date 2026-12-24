---
name: "LongTail-TTS"
genre: "tts-audio"
url: "https://huggingface.co/SakanaAI/longtail-tts"
model: "SakanaAI/longtail-tts"
license: "other"
downloads: 0
likes: 9
created: "2026-12-23"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "読み精度の数値は作者がREADMEで示した評価結果で、独立した実測ではありません。READMEはサンプリングやハードウェアにより結果が変わり得ると記載しています。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/studio_yebisu/status/2135889877686509755"]
fetched_at: "2026-12-24T09:45:08.902941+00:00"
---

# LongTail-TTS

## 出来ること

- 日本語の文章を音声合成し、書き言葉ではよく使われる一方で読みが難しい漢字語の読み上げを狙ったモデル。公式READMEでは、推論時にルビや読みのヒントを与えず平文を入力できると説明されています。

## 目的・背景

- 作者の説明によると、話し言葉のデータだけでは学習されにくい難読語の読みを改善するため、実音声とHardToRead（HTR）合成音声データを使ってQwen3-TTS 1.7Bを追加学習しています。README掲載の精度は作者側の評価値で、独立検証済みの結果としては扱っていません。

## 収録ファイル

- Hugging Faceモデルページで重みを配布。モデルカードの詳細本文はこの確認では取得できませんでした。公式GitHub READMEによれば、重みと内蔵話者データ等は非商用ライセンスの対象です。

## 実行条件

- 公式README記載のローカル実行条件はLinux、Python 3.12、uv、NVIDIA GPU（H200・CUDA 12.9でテスト）。READMEにはOpenRouterを使う選択肢も記載されていますが、API利用は有料とされています。

対応言語: 日本語テキストの音声合成。公式READMEがJapanese text-to-speechモデルと説明。その他の入力言語への対応は資料から確認できません。（出典: https://github.com/SakanaAI/longtail-tts）
日本語対応: 日本語テキストの音声合成に対応。READMEには日本語文の実行例が掲載されています。（出典: https://github.com/SakanaAI/longtail-tts）

## 使い方

- 公式READMEの例: `uv sync --frozen --extra local`、仮想環境を有効化後、`python -m longtail_tts.inference --text '大人気ない二人が、大人気の菓子を奪い合う。' --output sample.wav`。初回利用時にモデル等が自動ダウンロードされます。ここではコード実行や実機確認はしていません。

## 変更履歴

- 2026-12-24: 初回登録

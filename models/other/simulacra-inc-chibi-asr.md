---
name: "chibi-asr"
genre: "other"
url: "https://huggingface.co/simulacra-inc/chibi-asr"
model: "simulacra-inc/chibi-asr"
license: "apache-2.0"
downloads: 2724
likes: 4
created: "2026-12-19"
updated: "2026-12-19"
flags: []
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/nagi_aiwatch/status/2135338961577062795"]
fetched_at: "2026-12-23T01:43:06.015945+00:00"
---

# chibi-asr

## 出来ること

- 公式READMEによると、16 kHz音声から漢字かな交じりの表示テキストとカタカナの読みを出力する日本語音声認識モデル。発話中は0.64秒ごとに途中のテキストを出力し、発話後に全体を再認識して確定する。ブラウザ用int8重みは30.0 MB、WebAssemblyメモリは61.3 MBと記載されている。精度・速度の数値は作者側のベンチマーク報告であり、ここでは独立実測として扱わない。

## 目的・背景

- 作者は、Webアプリに組み込みやすい小型の日本語音声認識モデルとして公開したと説明している。記事ではブラウザ内で音声を処理し、サーバーに送らない設計と述べている。

## 収録ファイル

- Hugging Faceの対象リポジトリにあるモデル重みと設定ファイル。公式READMEのPython手順はmodel.safetensorsとconfig.jsonを取得する。コードと重みはApache-2.0とREADMEに記載。

## 実行条件

- 公式README記載のPython利用条件はPython 3.11以降、uv、PyTorch、NumPy、safetensors。CPUで認識可能。ブラウザ利用は作者記事にnpmのchibi-runtimeとWebAssemblyを使う例がある。

対応言語: 音声認識入力は日本語。出力は漢字かな交じりの表示テキストとカタカナ読み。（出典: https://github.com/simulacra-inc/chibi-asr）
日本語対応: 日本語音声認識に対応。16 kHz音声を入力し、表示テキストとカタカナ読みを出力する。（出典: https://github.com/simulacra-inc/chibi-asr）

## 使い方

- 作者記事のブラウザ手順: `npm install chibi-runtime`。`import { load } from "chibi-runtime/asr"` の後、`await load("chibi-asr")` でロードし、16 kHzのInt16Arrayを `recognizer.recognize(samples)` に渡して表示テキストと読みを得る。ストリーミングでは `recognizer.listen()` を作り、到着した音声を `listener.push(samples)` に渡す。Python手順: `pip install git+https://github.com/simulacra-inc/chibi-asr`、続けて `hf download simulacra-inc/chibi-asr model.safetensors config.json --local-dir chibi-asr`。`chibi_asr.load("chibi-asr")` でロードし、16 kHzの-1〜1のfloatサンプルを `rec.recognize(samples)` に渡す。これらは記事・README記載の手順であり、この登録時点で実環境での実行や再現性は確認していない。

## 変更履歴

- 2026-12-23: 初回登録

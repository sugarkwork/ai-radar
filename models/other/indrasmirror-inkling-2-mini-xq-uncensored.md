---
name: "Inkling-2-Mini-XQ-Uncensored"
genre: "other"
url: "https://huggingface.co/IndrasMirror/Inkling-2-Mini-XQ-Uncensored"
model: "IndrasMirror/Inkling-2-Mini-XQ-Uncensored"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能・評価値は配布者が記載した測定結果で、独立検証ではない。評価条件やサンプル数に限りがあるものも含まれる。日本語対応は確認できない。"
downloads: 7695
likes: 11
created: "2026-11-20"
updated: "2026-12-01"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124383887883112472"]
fetched_at: "2026-12-26T21:05:49Z"
---

# Inkling-2-Mini-XQ-Uncensored

## 出来ること

- 配布者のモデルカードでは、テキストと画像を扱うGGUFモデルとして説明されている。画像入力にはvision encoderファイルと対応する推論エンジンの設定が必要。配布者は、コーディング等の評価結果や画像タスクの評価値も掲載しているが、これらは同カード内の報告値。

## 目的・背景

- Thinking Machines LabのInkling 2 Miniをベースに、配布者がUnbound v2の編集・自己蒸留重みを適用し、独自のXQ量子化パイプラインでGGUF化したと説明している。カードによるとXQパイプラインは非公開。モデルはループ構造を持つMoEで、総パラメータ数は26Bと記載されている。

## 収録ファイル

- モデルカード記載の主なファイルは、Inkling-2-Mini-XQ-Uncensored.gguf（13.93 GB）、画像用のmmproj-Inkling-2-Mini-XQ-Uncensored-F16.gguf（0.64 GB）、任意の投機的デコード用DSparkファイル（0.64 GB）。モデルカードでは、主モデルはUnbound v2版と説明されている。

## 実行条件

- モデルカードのXolotl向けクイックスタートはLinux + CUDAを条件として記載し、RTX 4090での実行例を示している。長いコンテキストでは量子化K/Vキャッシュを使う設定例があり、配布者は512Kコンテキストが24 GBカードに収まると報告している。別途、カードにはllama.cpp、vLLM、Ollama等の利用例も掲載されている。個別環境での互換性や実行結果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのXolotl例では、配布モデルをダウンロードし、公式Inkling-2-MiniのHFフォルダからtokenizerを書き出して設定ファイルにモデルパス等を指定し、`python -m serve.server`でサーバーを起動する。OpenAIおよびAnthropic互換のチャットAPIを提供するとカードに記載されている。画像入力時はmmprojファイルを指定する。詳細なコマンドと設定例は配布ページを参照。

## 変更履歴

- 2026-12-26: 初回登録

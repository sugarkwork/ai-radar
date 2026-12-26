---
name: "tiny-eco"
genre: "eval"
url: "https://github.com/n4ze3m/tiny-eco"
repo: "n4ze3m/tiny-eco"
license: "Apache-2.0"
stars: 26
language: "Python"
created: "2026-12-12"
updated: "2026-12-12"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 11215
archived: false
flags: ["unverified"]
risk_notes: "WER 11.37%は作者が公開7評価セットで得たと記載する値です。READMEによると評価セットは開発中に繰り返し参照されており、未見データでの評価ではありません。学習データの一部は非公開です。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132310876732408195"]
fetched_at: "2026-12-26T21:08:29.173773+00:00"
---

# tiny-eco

## 出来ること

- 16 kHz・モノラルのWAV音声を読み込み、英語の音声認識を行います。Node.jsから音声ファイルを文字起こしでき、ブラウザー版ではファイル、マイク、ブラウザータブからの音声に対応するとREADMEにあります。ライブ字幕では400 msごとに更新し、発話から約1.2秒後に語が確定すると記載されています。出力は小文字の単語で、句読点・大文字・数字は出力しません。

## 目的・背景

- READMEでは、9,947,502パラメーターの小規模な英語音声認識器として紹介されています。単語リストと単語文脈テーブルは学習済み重みではなく保存データとして利用されます。

## 依存関係

- README記載のNode.js利用手順では、Node.js、npm、ONNX Runtimeが関係し、モデルファイルはHugging Face CLIで取得します。PyTorch版の確認・学習手順にはPythonと、用途別の .[check] または .[train] 依存セットが記載されています。

## 実行条件

- READMEによるとCPUのみ・1スレッドで、ONNX Runtimeを使ってNode.jsまたはブラウザーで動作します。入力音声は16 kHz・モノラルWAVが必要です。強いアクセント、ノイズ、新しい固有名詞では認識が難しく、ライブ字幕は発話から約1.2秒遅れます。対応言語は英語のみとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語音声の認識対応はREADMEで確認できず、対応言語として明記されているのは英語のみ。（出典: https://github.com/n4ze3m/tiny-eco）

## 最短手順

- READMEの手順: `git clone https://github.com/n4ze3m/tiny-eco`、`cd tiny-eco`、`npm install`、`hf download n4ze3m/tiny-eco --local-dir tiny-eco` を実行し、`node read.mjs talk.wav` で認識します。MP3などは `ffmpeg -i talk.mp3 -ac 1 -ar 16000 talk.wav` の例で16 kHz・モノラルWAVへ変換します。

## 変更履歴

- 2026-12-26: 初回登録

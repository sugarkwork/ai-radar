---
name: "BlueTTS"
genre: "tts-audio"
url: "https://github.com/maxmelichov/BlueTTS"
repo: "maxmelichov/BlueTTS"
flags: ["unverified"]
risk_notes: "音声品質やクローン類似度などの数値はREADME記載の作者による測定結果で、独立した実測ではありません。"
stars: 244
forks: 31
open_issues: 0
size_kb: 6586
language: "Python"
created: "2026-02-27"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 15
commits_90d: 69
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2123861436136931508"]
fetched_at: "2026-12-26T04:51:25.461424+00:00"
---

# BlueTTS

## 出来ること

- ONNX Runtime上でテキスト音声合成を行います。READMEには、参照音声を使った声のクローン、音声チャンクを順次返すstream()、OpenAI互換の音声合成サーバーが記載されています。

## 目的・背景

- READMEは、多言語TTSとして紹介しています。作者の説明では、参照音声から話者の声質やピッチ水準を取り込みますが、話し方や感情表現は安定して再現されず、感情・スタイル専用の制御もありません。これらの品質説明と測定値はREADMEに記載された作者の報告です。

## 依存関係

- READMEのQuick startではuv syncを実行します。英語・ドイツ語・スペイン語・イタリア語・ロシア語のG2Pにはpolyg2pを使用し、ヘブライ語には配布バンドル内のRenikudPlus、イディッシュ語にはバンドル内のfrontend/yiを使用すると記載されています。

## 実行条件

- READMEに記載された利用例はPython APIで、ONNXモデルと音声設定ファイルを指定して合成します。BlueV3の声クローンではcore installを使い、参照音声の任意のサンプルレートとチャンネル数を受け付けると説明されています。READMEにはOSごとの実行条件の全容は記載されていません。

対応言語: READMEに列挙された対応言語はヘブライ語、英語、スペイン語、イタリア語、ドイツ語、ロシア語、イディッシュ語。（出典: https://github.com/maxmelichov/BlueTTS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、リポジトリをcloneしてuv syncを実行し、Hugging Face HubからBlueV3-onnxのonnx・voices・frontendを取得します。Pythonでblue_onnx.BlueTTSを初期化し、synthesize(text, lang=...)を呼び出して音声を生成します。ストリーミングはtts.stream(long_text, lang=...)でチャンクを取得します。

## 変更履歴

- 2026-12-26: 初回登録

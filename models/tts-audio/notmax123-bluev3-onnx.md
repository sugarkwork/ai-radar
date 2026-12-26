---
name: "BlueV3-onnx v3.0.1"
genre: "tts-audio"
url: "https://huggingface.co/notmax123/BlueV3-onnx"
model: "notmax123/BlueV3-onnx"
license: "mit"
flags: ["unverified"]
risk_notes: "日本語の対応可否は一次資料で確認できず不明。投稿記載のXeon 2 vCPUでの5.4×/9.5×という速度値は、確認した公式資料では裏付けられない。"
downloads: 0
likes: 21
created: "2026-07-11"
updated: "2026-12-01"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2123861436136931508"]
fetched_at: "2026-12-26T04:51:04Z"
---

# BlueV3-onnx v3.0.1

## 出来ること

- 作者の公式READMEによると、BlueV3-onnxはONNX Runtimeで動く多言語TTSモデルで、参照音声からのゼロショット音声生成、文単位のチャンク配信、OpenAI互換の`POST /v1/audio/speech`サーバーに対応する。作者は参照音声から声質やピッチ水準を取り込み、話し方・表現の再現は不安定と説明している。これは作者の説明および記載された評価であり、独立した実機検証ではない。

## 目的・背景

- 音声生成をローカル環境で行うためのBlueV3 v3.0.1（checkpoint 702000）のONNX配布バンドル。READMEでは自然な読み上げペース、言語別テキスト前処理、参照音声による声の指定を説明している。感情・スタイルの専用制御はないと作者が記載。

## 収録ファイル

- モデルカード記載の主な内容は`onnx/`（推論グラフとreference encoder等）、`onnx_plain/`、`engine/`、`engine_plain/`、`voices/`（15種）、`frontend/`、およびBlueTTS側で必要な`blue-release.patch`。モデルカードではコード本体を作者のBlueTTS GitHubリポジトリとして案内している。

## 実行条件

- 作者のREADMEではPython 3.12以上とuvを要求し、Linux x86-64/aarch64、Apple Silicon搭載macOS 14以上、Windows x64を対応プラットフォームとしている。BlueV3バンドルは`blue_onnx`で利用し、READMEのQuick startではリポジトリを取得して`uv sync`し、Hugging Faceから`onnx/`、`voices/`、`frontend/`を取得する。Windows環境の言語フロントエンド差異などの詳細は配布元資料を確認すること。

対応言語: 公式モデルカードとREADMEが挙げる対応言語はヘブライ語、英語、ドイツ語、スペイン語、イタリア語、ロシア語、イディッシュ語。スペイン語は既定でカスティーリャ語、READMEにはes-419設定の説明もある。（出典: https://huggingface.co/notmax123/BlueV3-onnx）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例では`BlueTTS(onnx_dir="bluev3_onnx/onnx", style_json="voices/noa.json")`を作成し、`synthesize(text, lang="en")`で音声を生成する。自分の参照音声を使う場合は`ref_wav`を渡すか、`voice_from_wav`でvoice JSONを作る。配信は`tts.stream(long_text, lang="en")`、APIサーバーは`uv sync --extra server`後に`examples/openai_server.py`を起動する手順がREADMEにある。

## 変更履歴

- 2026-12-26: 初回登録

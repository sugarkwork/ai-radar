---
name: "sanoTTS"
genre: "tts-audio"
url: "https://huggingface.co/ampixa/sanoTTS"
model: "ampixa/sanoTTS"
license: "gpl-3.0"
downloads: 589521
likes: 269
created: "2026-07-13"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "作者のREADMEでは、26,435パラメータのen-hfc-26kは対応MCU向けにコンパイルできる一方、実機での動作・速度は未測定とされています。ESP32-S3での実時間動作という作者の説明は、別のモデルに関するものとして記載されています。モデル全体はGPL-3.0、PythonコアはMITとの作者説明がありますが、音色ごとに上流データの条件が異なります。利用する音色の個別ライセンスを確認してください。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136828879063118204"]
fetched_at: "2026-12-26T15:44:26+00:00"
---

# sanoTTS

## 出来ること

- 小規模なニューラル音声合成モデル群。作者はPython、ブラウザーのWebAssembly、Arduino／PlatformIO向けの利用方法を案内し、音声をチャンク単位で生成するストリーミングAPIも説明しています。

## 目的・背景

- 小型モデルで端末上の音声合成を行うことを目指すプロジェクトです。作者のモデルカードには、モデル規模が104,215〜2,272,145パラメータとあります。26,435パラメータの英語音色en-hfc-26kも別途説明されています。

## 収録ファイル

- Hugging Faceリポジトリに音色パッケージと音声サンプルがあります。作者の説明では、pipからの音色取得先はこのリポジトリが既定です。

## 実行条件

- Pythonはsanotts、ブラウザー／Node.jsはsanotts-web、Arduino／PlatformIOは公式リポジトリのライブラリを使う方法が案内されています。追加音色にはpiper等の依存パッケージが必要な場合があります。26k音色のMCU向けC99実装は約25〜40 KBのarena RAMを使うとREADMEにありますが、README記載時点で実機速度は未測定です。

対応言語: 作者のモデルカードでは、Hugging Face／pipの音色群は50言語、ブラウザーの音色選択は30言語と説明しています。音色群には日本語のja-nanoが掲載されています。音色ごとに利用可能なランタイムやライセンス条件が異なります。（出典: https://huggingface.co/ampixa/sanoTTS）
日本語対応: 作者のREADMEは日本語のja-nanoを列挙し、モデルカードの言語一覧にもJapaneseがあります。公式READMEの別項目には、別プロジェクトのsanoTTS-jpはこのリポジトリに含まれないと明記されています。ここで確認できるのは本リポジトリのja-nano音色です。（出典: https://github.com/Ampixa/sanoTTS/blob/master/README.md）

## 使い方

- Pythonでは `pip install sanotts` 後に `sanotts say "Hello" --voice heart-nano -o hello.wav` と実行する例があります。26k音色など一部音色では追加依存が案内されています。Web、Arduino／PlatformIOの導入手順と例は公式READMEを参照してください。

## 変更履歴

- 2026-12-26: 初回登録

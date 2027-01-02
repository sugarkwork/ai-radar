---
name: "chibi-asr-v2"
genre: "tts-audio"
url: "https://huggingface.co/simulacra-inc/chibi-asr-v2"
model: "simulacra-inc/chibi-asr-v2"
license: "apache-2.0"
downloads: 0
likes: 2
created: "2026-12-31"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "精度・遅延・ノイズ条件の数値は作者側のベンチマーク報告で、独立実測ではない。ブラウザ版INT8では公式READMEの19クリップ確認中、13クリップでfloat32版と同じ文字列だったと報告されている。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2138943313726288116"]
fetched_at: "2027-01-02T02:25:44Z"
---

# chibi-asr-v2

## 出来ること

- 日本語の16 kHz音声を認識し、発話中に320 ms単位で逐次テキストを出力するか、発話全体をまとめて認識する。公式モデルカードは25.0Mパラメータと記載。フィラーの出力切替と、登録語を優先する機能がある。ブラウザではchibi-runtime 0.7.0以降を使い、INT8版をWebAssemblyで実行できる。

## 目的・背景

- 公式READMEによると、ストリーミングと発話全体の認識を同一の重みで扱うZipformer transducer。学習時に320 ms、640 ms、1.28 sおよび発話全体のチャンク条件を用い、雑音・音楽・残響などを音声に混合したと説明されている。CERはasr-ja-bench v2.0で評価し、公式READMEではchibi-asr-v2の発話全体CER strict 6.95%、Whisper large-v3は7.12%と報告。比較条件の詳細は公式ベンチマーク資料を参照。

## 収録ファイル

- Hugging Faceモデルページにはfloat32チェックポイント model.safetensors と config.json（合計100.1 MB）、ブラウザ向けGGUFのINT8（29.3 MB）およびINT4（18.7 MB、精度低下の記載）が掲載されている。コードと重みのライセンスはApache-2.0。

## 実行条件

- Python利用はPython 3.11以降とuvが必要で、認識にはPyTorch、NumPy、safetensorsを使用し、CPUで実行可能と公式READMEに記載。ブラウザ利用はchibi-runtime 0.7.0以降でWebAssembly・1スレッド、入力は16 kHzのFloat32ArrayまたはInt16Array。公式READMEは、INT8化で一部出力が変わること、音声なしの入力ではビームサーチが短い語を出す場合があることも記載している。

対応言語: 公式資料が説明・評価対象としているのは日本語音声認識。ほかの入力言語への対応は資料から確認できない。（出典: https://huggingface.co/simulacra-inc/chibi-asr-v2）
日本語対応: 日本語音声認識に対応。16 kHz入力で、発話全体または320 ms単位のストリーミング認識を提供。（出典: https://huggingface.co/simulacra-inc/chibi-asr-v2）

## 使い方

- Pythonでは公式GitHubリポジトリの手順に従って依存関係を導入し、Hugging Face CLIでmodel.safetensorsとconfig.jsonを取得して chibi_asr_v2.load(...) を呼び出す。rec.recognize(samples)で発話全体を、rec.stream(...).accept(block)で逐次認識できる。ブラウザでは chibi-runtime/asr-v2 の load("chibi-asr-v2") で読み込み、stream.accept(samples)へ音声ブロックを渡す。具体的なコード例と注意点は公式READMEに記載。

## 変更履歴

- 2027-01-02: 初回登録

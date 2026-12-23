---
name: "Webアプリにすぐ組み込める小さな音声認識モデルを作りました！"
genre: "article"
url: "https://nyosegawa.com/posts/chibi-asr/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "手順と性能値は記事中の著者による説明・報告であり、こちらでは実機での動作や再現性を確認していない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/nagi_aiwatch/status/2135338934725136466"]
fetched_at: "2026-12-23T01:43:20.907361+00:00"
---

# Webアプリにすぐ組み込める小さな音声認識モデルを作りました！

## テーマ

- chibi-asrの概要と利用手順。16 kHz音声から表示用テキストとカタカナの読みを出す日本語音声認識モデルについて、WebAssemblyを使ったブラウザ内実行とPythonからの利用方法を解説する。

## 著者の主張

- 著者は、モデルがブラウザ内で動作し音声をサーバーへ送らないこと、int8版のモデルファイルが30.0 MBであることを説明している。速度はApple M5のChrome・1スレッドで測ったRTFx 29.7、asr-ja-bench v1.1での文字誤り率は12.1%と報告。自由な講演音声や字幕のように高い正確さが必要な用途は苦手で、大きいモデルが適するとしている。これらの性能・効果の記述は著者の報告である。

## 裏取り・注意点

- 記事には、Webページでの利用手順として`npm install chibi-runtime`、`load("chibi-asr")`によるモデル読み込み、16 kHzのInt16Arrayを渡す`recognize`と`listen`の例がある。`listen`は音声の区切りを音量で判定し、モデルはHugging Faceから取得してブラウザキャッシュに保存すると説明されている。Python利用では`pip install git+https://github.com/simulacra-inc/chibi-asr`等の手順を掲載。手順・仕様と測定値は記事内の著者説明として記録し、独立した動作確認や再現性の確認はしていない。

対応言語: 日本語音声の認識を対象とするモデル。記事は16 kHz音声から表示テキスト（漢字かな交じり文）と読み（カタカナ）を出力すると説明。（出典: https://nyosegawa.com/posts/chibi-asr/）
日本語対応: 対応あり。記事が日本語音声認識モデルと説明し、入力音声から日本語の表示テキストとカタカナの読みを出力する。（出典: https://nyosegawa.com/posts/chibi-asr/）

## 出典

- 逆瀬川ちゃん本人による解説記事。公開日として記事に2026-12-21と表示。

## 変更履歴

- 2026-12-23: 初回登録

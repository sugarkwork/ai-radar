---
name: "Kokoro-82M"
genre: "tts-audio"
url: "https://huggingface.co/hexgrad/Kokoro-82M"
model: "hexgrad/Kokoro-82M"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "記事の速度・VRAM・音声内容は投稿者の単一環境での報告。複数条件での独立検証ではなく、投稿者自身も合成音声の聴感確認をしていないと記載。公式の対応言語一覧は音声の存在を示すもので、品質は言語や音声で差があり得ると公式資料が注意している。"
downloads: 13900526
likes: 7615
created: "2024-12-26"
updated: "2025-04-10"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:07:18.963914+00:00"
---

# Kokoro-82M

## 出来ること

- 82MパラメータのオープンウェイトTTSモデル。記事では日本語音声を生成し、作者はKokoro 0.9.4、声 jf_alpha、lang_code='j' で7.6秒の音声を生成したと報告している。

## 目的・背景

- ローカルAIモデルの導入・動作確認記事の一部として、1TB容量別リスト掲載モデルをWindows環境で試した記録。Kokoroについては導入条件、生成時間、依存関係でのつまずきが記載されている。

## 収録ファイル

- 公式モデルページにはモデル重みと README.md、VOICES.md などが掲載されている。記事のKokoro節はモデルの導入・実行結果を扱い、記事内で個別の配布ファイル一覧は示していない。

## 実行条件

- 記事の環境はWindows、Python 3.11のvenv、PyTorch 2.11.0+cu128。Kokoro 0.9.4とmisakiを使用し、日本語のpyopenjtalkビルドが通らなかったためビルド済みpyopenjtalk-plusで代替、辞書は `python -m unidic download` で導入したと投稿者が記載。これは記事に記録された環境固有の手順で、他環境での再現性は確認されていない。

対応言語: 公式VOICES.mdに列挙された言語・音声: American English 20、British English 8、日本語5、中国語（普通話）8、スペイン語3、フランス語1、ヒンディー語4、イタリア語2、ブラジルポルトガル語3。計8言語・54音声。（出典: https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md）
日本語対応: 公式VOICES.mdに日本語音声4F・1Mを掲載。記事の投稿者はlang_code='j'、jf_alphaで日本語音声合成を試したと報告。公式資料は非英語の対応がG2Pや学習データの不足で薄い場合があると注意しており、個別環境での品質や記事の出力内容は独立検証されていない。（出典: https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md）

## 使い方

- 記事に記載された例では `lang_code='j'` と声 `jf_alpha` を指定して音声合成を実行。投稿者はロード2.3秒、7.6秒音声の生成4.8秒（CUDA）と報告している。公式モデルカードの基本例では `kokoro` と `soundfile` を導入し、`KPipeline` に言語コードを渡してテキストと声を指定する。

## 変更履歴

- 2026-12-27: 初回登録

---
name: "Webアプリにすぐ組み込める小さな音声合成モデルを作りました！"
genre: "tts-audio"
url: "https://nyosegawa.com/posts/chibi-tts-and-chibi-yomi/"
published: "2026-12-19"
flags: ["unverified"]
risk_notes: "記事に記載された性能値、実行結果、料金・所要時間は著者の報告で、独立した実機検証ではありません。環境や依存物の版による再現性は未確認です。公式chibi-tts READMEのPythonクイックスタートは記事とAPI・モデル名が異なるため、記事の各手順は記事記載時点のものとして参照してください。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/29meat_ai/status/2134246593155244229"]
fetched_at: "2026-12-21T02:01:54.969356+00:00"
---

# Webアプリにすぐ組み込める小さな音声合成モデルを作りました！

## テーマ

- 作者本人による、日本語音声合成モデルchibi-ttsと読み・アクセント推定モデルchibi-yomiの紹介と利用手順。記事にはWebページへの組み込み、Pythonからの利用、声の追加方法が記載されています。

## 著者の主張

- 著者は、chibi-ttsとchibi-yomiがWebAssemblyとしてブラウザ内で動き、入力テキストをサーバーへ送らないと説明しています。また、ブラウザ用ファイルはchibi-ttsが3.1 MB、chibi-yomiが6.8 MB、声はyamatoとmioの2種類で、10〜30秒の録音から声を追加できると述べています。記事記載の性能測定はApple M5のChromeやAMD EPYC環境での著者による測定です。

## 裏取り・注意点

- 記事にはnpm install chibi-runtimeとJavaScriptの利用例、Pythonパッケージの導入・重みの取得・合成例、add-voiceコマンド例が具体的に記載されています。公式chibi-tts READMEも確認しました。READMEはPython 3.11以降とuvを要件として挙げ、CPUでの合成を説明していますが、PythonクイックスタートのAPI・モデル名は記事の例と異なります。記事のWeb利用例はchibi-runtimeを使うものです。記事記載の結果や性能は著者の報告として扱い、独立実測とは区別してください。

対応言語: 日本語のテキスト読み上げ。英単語を含む文も扱うと記事に記載。（出典: https://nyosegawa.com/posts/chibi-tts-and-chibi-yomi/）
日本語対応: 対応。chibi-ttsは日本語テキストから音声を合成し、chibi-yomiが読みとアクセントを決めると記事に記載。（出典: https://nyosegawa.com/posts/chibi-tts-and-chibi-yomi/）

## 出典

- 作者本人の記事: https://nyosegawa.com/posts/chibi-tts-and-chibi-yomi/\n公式chibi-tts README: https://github.com/simulacra-inc/chibi-tts

## 変更履歴

- 2026-12-21: 初回登録

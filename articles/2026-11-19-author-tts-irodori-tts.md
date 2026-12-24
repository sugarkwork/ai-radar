---
name: "日本語TTSはこれ一択にしてる。Irodori-TTSの導入と使い方、色褪せない理由まで"
genre: "tts-audio"
url: "https://note.com/sakusakujapan/n/n1e2c2a181fcf"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "記事はv4.1-Smallを現行標準として説明していますが、確認した公式READMEはv5のみを対象としています。記事にあるVRAM約6GB、絵文字45種、各運用の効果や作者の生成経験は独立確認していません。記事中のMITライセンスの説明はコードと重みの条件を一括りにしており、利用時は対象版ごとの公式ライセンスを確認してください。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/sakusaku_japan/status/2123261831892664358"]
fetched_at: "2026-12-24T14:43:02.443852+00:00"
---

# 日本語TTSはこれ一択にしてる。Irodori-TTSの導入と使い方、色褪せない理由まで

## テーマ

- Irodori-TTSを使った日本語音声合成について、導入手順、音声の指定方法、絵文字タグ、長編音声制作時の運用を解説する記事。

## 著者の主張

- 著者は、小説の音声版を複数制作し、数百から千近いセグメントを生成した経験から、気に入った参照音声を固定する、感情タグを文頭に置く、発声タグは該当箇所に置く、崩れた場合は文章変更より先にシードを変える、長文を分割して結合する、といった手順を紹介しています。絵文字ごとの効き方やVRAM約6GBという目安も著者の説明です。

## 裏取り・注意点

- Irodori-TTS公式READMEには、Python 3.12以上とuvを使う導入手順、Gradio UI、音声参照、キャプション、タグ、シード指定が記載されています。記事が説明するv4.1-Smallと公式READMEで確認できたv5は版が異なるため、現在の手順や仕様として読み替えないでください。作者が報告する制作経験、VRAM使用量、タグの効果は独立実測ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://note.com/sakusakujapan/n/n1e2c2a181fcf
公式README: https://github.com/Aratako/Irodori-TTS/blob/main/README.md

## 変更履歴

- 2026-12-24: 初回登録

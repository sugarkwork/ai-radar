---
name: "ローカルAIと人間同士のように会話できる「Haru-4B」を試す"
genre: "tts-audio"
url: "https://forest.watch.impress.co.jp/docs/serial/usecopilotpc/2159732.html"
published: "2026-11-27"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/madonomori/status/2126088892680184248"]
fetched_at: "2026-12-31T17:38:22.927949+00:00"
---

# ローカルAIと人間同士のように会話できる「Haru-4B」を試す

## テーマ

- ローカルで動作する全二重音声対話モデルHaru-4Bを試し、Windows PCでの起動方法と会話体験を紹介する。

## 著者の主張

- 筆者はWindows 11とGeForce RTX 4080 16GB、speech.cpp v0.11.2、Haru-4BのQ8_0版を使い、`speech.exe serve haru-4b:q8_0 --open`を実行。ブラウザーで［Talk］タブと［Japanese］を選び、［Start talking］を押してマイクを許可する手順を記載している。筆者環境では会話中のVRAM使用量が10GBを超えたと報告。笑いや戸惑いを含む発話や素早い反応があった一方、知識量や会話の継続には限界があり、現状で実用的な音声チャットAIとは言いにくいという感想を述べている。

## 裏取り・注意点

- 記事の起動手順、VRAM使用量、会話の評価は筆者の環境での報告であり、独立した実機検証ではない。Haru公式READMEは全二重の音声対話モデルとして説明し、会話対応言語に日本語を含む9言語を列挙している。公式Quick startではHaru-4Bについて約12GBのNVIDIA GPUを目安としている。公式READMEはHaru-4Bを事前学習済みベースモデルとし、事実の信頼できる情報源ではなく、アシスタントのように指示に従うモデルでもないと説明する。記事内のQ8_0実行例とVRAM所見は筆者の環境に限った情報として扱う。

対応言語: Haru公式READMEが会話対応言語として列挙: 英語、スペイン語、ポルトガル語、ドイツ語、フランス語、中国語、日本語、ロシア語、韓国語。（出典: https://github.com/higurashi-ai/Haru）
日本語対応: 公式READMEは会話対応言語に日本語を列挙。記事も［Language］で［Japanese］を選ぶ手順を記載している。（出典: https://github.com/higurashi-ai/Haru）

## 出典

- 記事本文・公開日: https://forest.watch.impress.co.jp/docs/serial/usecopilotpc/2159732.html
Haru公式README: https://github.com/higurashi-ai/Haru
speech.cpp v0.11.2リリース: https://github.com/nyosegawa/speech.cpp/releases/tag/v0.11.2
Haru開発者の技術記事: https://blog.higurashi.ai/melte/haru4b-ja/

## 変更履歴

- 2026-12-31: 初回登録

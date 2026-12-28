---
name: "PangramのAI検出器は考えられているほど信頼できない可能性—新たなテストが示す問題"
genre: "article"
url: "https://the-decoder.com/pangrams-ai-detector-isnt-nearly-as-trustworthy-as-some-people-think-new-testing-shows/"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "記事はXDA Developersのテストを二次的に紹介している。テスト条件や結果の独立再現はこの記事だけでは確認できず、Pangramの性能に関する結論は著者および紹介元の報告として扱う。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/x_autonomy/status/2137255090708963605"]
fetched_at: "2026-12-28T04:04:21.366185+00:00"
---

# PangramのAI検出器は考えられているほど信頼できない可能性—新たなテストが示す問題

## テーマ

- 文章のAI生成検出器Pangramの判定が、入力方法、文章の文体、製品のバージョンなどで変わりうるというテスト報告と、そのスコアの扱い方。

## 著者の主張

- THE DECODERの記事は、XDA Developers編集者Adam Conwayのテスト報告を紹介している。記事によると、引用符の有無や貼り付け方法、PDF保存に使うソフトによって判定が変化し、音声入力後に手直しした文章にもAI生成判定が残った例があった。また、古い時代の報道文体を模したChatGPT文章では人間執筆と判定され、同じ題材の現代的な文体ではAI生成と判定された例や、Pangram 4.1と4.2で判定が変わった例も報告されている。記事の著者は、スコアを調査の一材料として扱う余地はあるが、単独の判断根拠にすべきでないと論じている。

## 裏取り・注意点

- この記事で確認できるのはTHE DECODERによるテスト内容の紹介と著者の評価であり、掲載されたテストの独立再現や、全利用条件での検出性能は確認できない。記事はConway自身もPangramを概ね正確と評価しつつ、世間や会社の宣伝が示すほどではないとした、と記している。紹介元の詳細なテスト記事はリンクされているが、今回そのページ本文は取得できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- THE DECODER「Pangram's AI detector isn't nearly as trustworthy as some people think, new testing shows」。記事本文および表示された公開日を確認。

## 変更履歴

- 2026-12-28: 初回登録

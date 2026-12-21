---
name: "DeepSeek API に音声と検索、1時間の文字起こしは約12セント"
genre: "article"
url: "https://lifemakers.com/articles/deepseek-api-app-features-voice-search-pricing"
published: "2026-11-14"
flags: ["unverified"]
risk_notes: "記事の検索料金は単独APIの料金。公式料金表では2026年11月18日以降、モデル経由のサーバー側検索・ページ取得のツール呼び出し自体は無料で、結果のトークン利用料がかかる。音声割引の終了日は確認できない。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/LifeMakersCom/status/2121371300492968428"]
fetched_at: "2026-12-21T06:36:30.134421+00:00"
---

# DeepSeek API に音声と検索、1時間の文字起こしは約12セント

## テーマ

- DeepSeekの検索、ファイル解析、URL読み取り、安全チェック、音声APIの利用条件と料金。文字起こしや書類読み取りの費用を身近な単位で紹介する記事。

## 著者の主張

- LifeMakers 編集デスクは、通常料金で音声1時間の文字起こしが約12セント、100ページのPDF読み取りが約2セントになると換算。APIキーの発行、データ送信先、公開アプリの運用責任にも注意を促す。

## 裏取り・注意点

- 公式発表ではdeepseek-flashがMessages、Responses、Chat Completionsで検索・ファイル入力・URL読み取り・安全チェックを提供。検索はdeepseek_web_search、URL読み取りはdeepseek_read_urlで有効化する。OCR・ASR・TTS等は単独APIもある。公式料金はASR $0.116/音声時間、OCR $0.225/1,000ページ。ASRとTTSの期間限定価格はそれぞれ$0.058/時間、$0.225/1万文字。TTS通常価格は$0.45/1万文字。単独ASRは1リクエスト120秒・8 MiBまでで、1時間の録音には分割が必要。日本語は公式ASR・TTS文書に記載されている。モデル経由の検索・取得には11月18日以降の課金変更がある。実機動作は未検証。

対応言語: ASRは中国語、広東語、英語、日本語、韓国語、ドイツ語、フランス語、スペイン語、ポルトガル語、イタリア語、ロシア語、アラビア語、ヒンディー語、インドネシア語、ベトナム語、タイ語、トルコ語、マレー語、フィリピン語、ポーランド語、ハンガリー語。音声から自動検出。（出典: https://api-docs.deepseek.com/guides/asr/）
日本語対応: 公式ASRの音声入力とTTSの読み上げに日本語（ja）を記載。（出典: https://api-docs.deepseek.com/guides/tts/）

## 出典

- 記事 https://lifemakers.com/articles/deepseek-api-app-features-voice-search-pricing
公式発表 https://api-docs.deepseek.com/news/news261113/
公式料金 https://api-docs.deepseek.com/quick_start/pricing/
公式ASR https://api-docs.deepseek.com/guides/asr/
公式TTS https://api-docs.deepseek.com/guides/tts/
公式ガイド https://api-docs.deepseek.com/guides/build_a_chatbot/

## 変更履歴

- 2026-12-21: 初回登録

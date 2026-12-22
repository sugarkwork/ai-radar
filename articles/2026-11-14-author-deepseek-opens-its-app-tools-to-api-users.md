---
name: "DeepSeek Opens Its App Tools to API Users"
genre: "article"
url: "https://ainewsway.com/news/deepseek-opens-its-app-tools-to-api-users"
published: "2026-11-14"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2121547361789059414"]
fetched_at: "2026-12-21T07:38:00.119174+00:00"
---

# DeepSeek Opens Its App Tools to API Users

## テーマ

- DeepSeekのチャットアプリ相当の検索、URL読取、ファイル解析、安全確認、音声機能をAPIから利用する方法を紹介する記事。著者はSeung Jung。

## 著者の主張

- 著者によると、deepseek-flashではMessages、Responses、Chat Completions経由で検索やファイル入力を利用できる。検索・URL読取はdeepseek_web_searchとdeepseek_read_urlで有効化する。Search、Fetch、OCR、ASR、TTSは単独APIとしても提供される。著者はAPIとデモを実機検証していないと明記している。

## 裏取り・注意点

- unverified。実用性・再現性は未確認。公式ガイドはdeepseek-flashを指定し、検索やURL読取をサーバー側で実行すると説明する。現在の公式料金表では同モデルの実体は1214版で、記事の1017版から更新されている。11月18日以降、モデルが起動する検索・Fetchは個別課金されず、返却結果がトークン課金対象となる。単独Search・Fetchは各1000成功リクエスト0.75ドル、OCRは1000ページ0.225ドル。ASRは音声1時間あたり通常0.116ドル、期間限定0.058ドル、TTSは1万文字あたり通常0.45ドル、期間限定0.225ドル。割引終了日は確認できない。公開サービスの安全確認と関連義務は開発者が担う。APIキーが必要。カード要否は確認できない。

対応言語: TTS出力は中国語（普通話・広東語）、英語、日本語、韓国語、マレー語、アラビア語、インドネシア語、タイ語、ベトナム語。STT入力はこれらにドイツ語、フランス語、スペイン語、ポルトガル語、イタリア語、ロシア語、ヒンディー語、トルコ語、フィリピノ語、ポーランド語、ハンガリー語を加える。いずれも言語を自動検出する。（出典: https://api-docs.deepseek.com/guides/asr/）
日本語対応: 公式資料はTTSの日本語出力とASRの日本語入力を明記。言語指定は不要。（出典: https://api-docs.deepseek.com/guides/tts/） / ASRは日本語音声入力に対応。（出典: https://api-docs.deepseek.com/guides/asr/）

## 出典

- 記事 https://ainewsway.com/news/deepseek-opens-its-app-tools-to-api-users
公式発表 https://api-docs.deepseek.com/news/news261113/
公式設定ガイド https://api-docs.deepseek.com/guides/build_a_chatbot/
公式料金表 https://api-docs.deepseek.com/quick_start/pricing/
音声合成 https://api-docs.deepseek.com/guides/tts/
音声認識 https://api-docs.deepseek.com/guides/asr/

## 変更履歴

- 2026-12-22: 初回登録

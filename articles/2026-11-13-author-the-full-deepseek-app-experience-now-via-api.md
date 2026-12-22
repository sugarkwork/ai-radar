---
name: "The full DeepSeek App experience, now via API"
genre: "article"
url: "https://api-docs.deepseek.com/news/news261113/"
published: "2026-11-13"
flags: ["unverified"]
risk_notes: "公式告知に記載の追加ツール料金は、その後の公式料金表で変更されている。2026-11-18以降、モデル呼び出しに伴うサーバー側検索・取得は個別課金されず、取得結果がトークン課金される。独立APIは別料金。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/iveyzen/status/2121594964064997528"]
fetched_at: "2026-12-21T08:27:01.426913+00:00"
---

# The full DeepSeek App experience, now via API

## テーマ

- DeepSeekがアプリの検索、文書入力、URL読み取り、安全性チェック、音声関連機能を開発者向けAPIに公開した際の公式告知。

## 著者の主張

- DeepSeekは、deepseek-flashでMessages、Responses、Chat Completionsから内蔵機能を利用できると説明する。検索にはdeepseek_web_search、URL読み取りにはdeepseek_read_urlを有効化する。思考モードでは複数ステップで検索とページ読み取りを行い、ファイル入力ではPDFやOffice文書などを会話に取り込む。Search、Fetch、OCR、ASR、TTSは独立APIとしても提供される。公式ガイドにはAPIキーを使うリクエスト例がある。公開向けサービスでは安全性チェックを有効にするよう案内している。

## 裏取り・注意点

- 公式告知とBuild a Chatbotガイドで機能と設定例を確認した。告知のフロントエンドはデモであり、ホストされたAPIサービスは別。公式料金表では現在deepseek-flashはV4.1-Flash-1214を指す。内蔵検索・取得の料金は告知時から変更されている。独立Search・Fetchは各1,000成功リクエスト当たり0.75米ドル、文書解析・OCRは1,000ページ当たり0.225米ドルと料金表に記載。API呼び出しや実機検証は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [公式告知](https://api-docs.deepseek.com/news/news261113/)／[公式変更履歴](https://api-docs.deepseek.com/updates/)／[Build a Chatbot](https://api-docs.deepseek.com/guides/build_a_chatbot/)／[Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/)

## 変更履歴

- 2026-12-22: 初回登録

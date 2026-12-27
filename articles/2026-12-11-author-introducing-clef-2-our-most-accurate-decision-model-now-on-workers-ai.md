---
name: "Introducing Clef 2: our most accurate decision model, now on Workers AI"
genre: "article"
url: "https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/"
published: "2026-12-11"
flags: ["unverified"]
risk_notes: "ベンチマークはCloudflareが公開テストセットで測定したとする結果で、独立検証ではありません。記事は実際の利用ワークロードで応答時間を測るよう案内しています。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2131922861757755522"]
fetched_at: "2026-12-27T06:26:22.117784+00:00"
---

# Introducing Clef 2: our most accurate decision model, now on Workers AI

## テーマ

- Cloudflareの意思決定モデルClef 2とWorkers AIでの利用方法。テキスト、JSON、画像を入力し、複数の質問に一度の処理で回答するモデルとして紹介されています。

## 著者の主張

- Cloudflareは、Clef 2が分類・推論・ツール呼び出しのベンチマークで旧Clefを上回ったと報告しています。例としてWhen2Callは72.5から96.7、PhishNChipsは79.4から99.8、MMLU-Proは66.0から91.0です。入力100万トークンあたり$0.24で、出力トークンは無料と記載されています。

## 裏取り・注意点

- 記事にはWorkers AIの実行例があり、画像を最大32枚、質問を最大64件まで扱えると記載されています。各画像への個別回答を求める場合は1リクエスト最大12枚です。音声・動画入力には対応しません。ベンチマーク値と速度はCloudflareの報告であり、他者による独立評価ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cloudflare公式Changelog「Introducing Clef 2: our most accurate decision model, now on Workers AI」

## 変更履歴

- 2026-12-27: 初回登録

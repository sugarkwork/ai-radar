---
name: "Fish Audio API Tutorial: TTS, Voice Cloning & Streaming"
genre: "article"
url: "https://www.bitdoze.com/fish-audio-api/"
published: "2026-12-02"
flags: ["unverified"]
risk_notes: "元投稿の案内にある s2.1-pro-free の無料提供期間は2026-11-30で終了。記事は2026-12-02更新で、旧モデルIDは終了後に有料の s2.1-pro として処理されると説明しており、現在の例は s3-pro-free を使用している。S3 Pro Free の提供終了時期と商用利用条件は、参照した公式資料では確定できない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/bitdoze/status/2126216956109877582"]
fetched_at: "2027-01-01T06:45:55.715554+00:00"
---

# Fish Audio API Tutorial: TTS, Voice Cloning & Streaming

## テーマ

- Fish Audio APIを使う開発者向けガイド。APIキーの用意、PythonとcurlからのTTS呼び出し、ストリーミング、音声クローン、ASR、料金・制限の確認方法を扱う。

## 著者の主張

- 著者は、Fish Audio APIのTTSは `POST /v1/tts` に認証情報とモデル指定を送り、音声データを受け取る構成だと説明する。記事にはPython SDKとcurlの例、環境変数によるキー設定、形式や音声モデルIDの指定例がある。著者は記事を公式クイックスタート等に沿って整理したと述べている。

## 裏取り・注意点

- Fish Audio公式クイックスタートと料金資料を確認。公式資料も現行の `s3-pro-free` を無料の開発・試作用モデルとして案内しており、`s2.1-pro-free` の2026-11-30終了後に関する記事の説明と整合する。記事のコード例は手順の説明として掲載するもので、この確認では実行や独立した動作測定をしていない。無料枠の継続期間や現行の商用条件は公式資料で明確に確認できないため、利用前に最新の条件を確認すること。

対応言語: 記事が説明するS2.1 Proは83言語対応。現行S3 Proの言語対応数は記事中で68言語とされる。いずれもTTSモデル別の説明であり、他のAPI機能の対応言語を意味しない。（出典: https://fish.audio/blog/s2-1-pro-free-api/）
日本語対応: TTSは日本語対応。公式S2.1 Pro告知は日本語を対応言語の例に含める。この記事の現行S3 Proに関する言語数の記載だけからは、日本語対応を確定しない。（出典: https://fish.audio/blog/s2-1-pro-free-api/）

## 出典

- 記事: https://www.bitdoze.com/fish-audio-api/（著者 Dragos、最終更新 2026-12-02）。公式クイックスタート: https://docs.fish.audio/developer-guide/getting-started/quickstart 。公式料金・レート制限: https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits 。旧モデルの無料期間告知: https://fish.audio/blog/s2-1-pro-free-api/

## 変更履歴

- 2027-01-01: 初回登録

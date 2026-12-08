---
name: "Cohere Transcribe 2を使ったライブ文字起こしWebアプリ"
genre: "article"
url: "https://simonwillison.net/2026/Dec/7/transcribe-2/"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "記事にはMacBook Proで動作させたとの作者報告があるが、必要なOS・ハードウェア仕様、依存関係、再現手順の詳細はこの記事だけでは確認できない。サロン業務での利用や費用削減効果も確認されていない。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/minervacosmetic/status/2130136958303351272"]
fetched_at: "2026-12-08T03:40:05.213706+00:00"
---

# Cohere Transcribe 2を使ったライブ文字起こしWebアプリ

## テーマ

- Cohere Transcribe 2の音声認識モデルを使い、音声ファイルのアップロードやマイク録音、ライブ文字起こしを行うWebアプリの紹介。

## 著者の主張

- 作者は、Claude Opus 5.5の支援でモデルをMacBook ProにインストールしてWebアプリを作成したと報告している。ライブ文字起こしでは、音声の短い間を検出し、開始地点からその時点までの音声を処理し、最大20秒まで音声クリップを伸ばしながら繰り返し処理する方法を使ったという。長い音声が加わると、表示済みの単語が置き換わることがあるとも説明している。これらは記事中の作者の報告で、独立した実測結果ではない。

## 裏取り・注意点

- 記事本文には、音声ファイルまたはマイク入力を使い、2種類のモデルの片方または両方で文字起こしするアプリの説明がある。モデル自体はライブ入力に直接対応せず、短い間を検出して音声を繰り返し処理する手法が記されている。記事は作者がMacで動かしたと報告するが、必要なOS・ハードウェア仕様や詳細なセットアップ手順、実用上の精度は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Simon Willison本人の記事「A web app for running live transcription through Cohere Transcribe 2」。https://simonwillison.net/2026/Dec/7/transcribe-2/

## 変更履歴

- 2026-12-08: 初回登録

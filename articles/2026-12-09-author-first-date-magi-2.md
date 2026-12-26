---
name: "First Date 制作記録：MAGI-2動画の音声をつなぐ編集手順"
genre: "article"
url: "https://www.reddit.com/r/HiggsfieldAI/comments/1ygfga5/first_date_a_twistending_ai_short_film_did_you/"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "手順と制作結果は投稿者の報告で、独立した再現・実機検証は未確認。リンクされたHiggsfieldプロジェクトの内容は今回確認できていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ahab_developer/status/2132697915613159453"]
fetched_at: "2026-12-26T13:12:10.258535+00:00"
---

# First Date 制作記録：MAGI-2動画の音声をつなぐ編集手順

## テーマ

- AI短編映画『First Date』の制作記録。会話シーンのカットごとに背景音が跳ぶ問題への対処を含む音声編集手順を紹介している。

## 著者の主張

- 投稿者は、MAGI-2の各テイクに薄い音楽と環境音が含まれ、映像の切り替わりで背景音が跳ぶため、Demucsで各テイクを声とそれ以外に分け、食堂の場面では声だけを残してMireloで作ったルームトーンを全体に敷いたと説明。声にはハイパス処理を行い、一部の音量とピッチを調整。音楽のフェードや音量も整え、音声を映像と同じフレームで切り、固定ゲインとリミッターで-14 LUFSに仕上げたという。音声編集にはffmpegとClaude Codeを使い、DAWは使わなかったと述べている。

## 裏取り・注意点

- 上記は投稿者本人による制作報告であり、独立した動作確認や再現検証はない。Demucs、ffmpeg等の利用や数値は投稿者の記述として扱う。リンクされたHiggsfieldプロジェクトは今回確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Redditの作者本人による制作記録](https://www.reddit.com/r/HiggsfieldAI/comments/1ygfga5/first_date_a_twistending_ai_short_film_did_you/)

## 変更履歴

- 2026-12-26: 初回登録

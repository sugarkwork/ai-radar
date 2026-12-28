---
name: "Subtitle Edit: 翻訳音声が長くなる行の処理改善"
genre: "article"
url: "https://github.com/SubtitleEdit/subtitleedit/pull/18124"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "unverified：PR投稿者は単体テスト、UIテスト、複数のffmpeg版での速度・無音短縮を確認したと報告しているが、通しの吹替音声を聴いての確認は未実施。記載された確認結果は投稿者の報告であり、独立実測ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ahab_developer/status/2137430310354915710"]
fetched_at: "2026-12-28T22:02:12.969833+00:00"
---

# Subtitle Edit: 翻訳音声が長くなる行の処理改善

## テーマ

- Subtitle Edit の「Translate speech」で、翻訳音声が元の発話より長く字幕行の利用可能時間に収まらない場合の調整方法とレビュー表示を改善するPR。

## 著者の主張

- PR投稿者によると、処理開始時にVAD無音圧縮と高品質タイムストレッチを有効にし、時間に収まらない行だけ無音部分を短縮する。最後の行は動画の終端を越えない範囲で最大1秒延長できる。レビュー画面では速度が1.5倍を超えた行をエラー色で示す。高品質タイムストレッチが従来は無効なffmpegオプションにより失敗していた問題も修正したとしている。

## 裏取り・注意点

- 公式PR本文には設定の挙動、ffmpegのrubberbandフィルターに渡していた無効なengineオプション、無音短縮の変更、および投稿者が実施したテスト条件が記載されている。投稿者はffmpeg 9での速度調整例、macOSアプリ同梱ffmpeg 9.1での複数速度テスト、ffmpeg 4.4・7.1・8.0・9.1での無音短縮確認を報告している。一方、通しの吹替を聴いての確認は未実施と明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Subtitle Edit公式PR #18124](https://github.com/SubtitleEdit/subtitleedit/pull/18124)

## 変更履歴

- 2026-12-28: 初回登録

---
name: "glib*hit: A 26-year-old glibc bug gives you root without a password"
genre: "article"
url: "https://glibchit.com/"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "影響条件や各ディストリビューションでの再現率は記事執筆者の報告であり、独立検証ではない。記事の個別の主張は配布元で確認した記述として扱う。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2138028795722690642"]
fetched_at: "2026-12-31T10:12:33.019315+00:00"
---

# glib*hit: A 26-year-old glibc bug gives you root without a password

## テーマ

- glibcのOUTPUT_CHARSET処理とUTF-7変換に起因する、setuidプログラム経由のローカル権限昇格について、原因・過去の変更・修正を追う技術解説。

## 著者の主張

- Wakefieldの著者らは、翻訳エラー文字列の終端処理に問題が生じ、制御可能なデータがfprintfの書式文字列として扱われることで権限昇格につながると説明している。記事は複数のLinuxディストリビューションでの再現結果、影響条件、glibc側の修正内容も報告している。

## 裏取り・注意点

- 記事には環境変数やUTF-7の挙動を示すコマンド例、関連するglibc変更・修正コミットへのリンク、影響条件と緩和策が掲載されている。再現率やディストリビューション別の実機結果は著者らの報告であり、独立実測とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Wakefield研究者による記事。記事内からglibcの変更履歴・修正コミットおよび関連アドバイザリへのリンクが示されている。

## 変更履歴

- 2026-12-31: 初回登録

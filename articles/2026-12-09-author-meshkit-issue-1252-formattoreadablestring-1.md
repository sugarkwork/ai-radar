---
name: "meshkit issue #1252：FormatToReadableStringが1文字入力を重複させる問題"
genre: "article"
url: "https://github.com/meshery/meshkit/issues/1252"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "未独立検証。再現結果と原因説明はissue投稿者の報告であり、独立した実測として確認したものではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/samtagon38824/status/2130721143359496482"]
fetched_at: "2026-12-28T09:33:31.671094+00:00"
---

# meshkit issue #1252：FormatToReadableStringが1文字入力を重複させる問題

## テーマ

- meshery/meshkitのmanifests.FormatToReadableStringにおいて、辞書に一致しない1文字入力が2文字に重複する問題。

## 著者の主張

- issue投稿者は、"A"が"AA"、"x"が"xx"になると報告している。utils/manifests/utils.goでfinalWordをinput[0]から初期化し、ループがi == 0を飛ばして終了した後、戻り値でinput[len(input)-1:]を追加するため同じ文字が重複する、という説明。再現例はmanifests.FormatToReadableString("A")。期待動作は入力をそのまま返すこと。

## 裏取り・注意点

- 上記の不具合内容、コードの説明、再現例はGitHub issue本文で確認した投稿者の記述。独立した再現やコード確認は行っていないため、未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GitHub issue #1252（2026-12-09公開）。

## 変更履歴

- 2026-12-28: 初回登録

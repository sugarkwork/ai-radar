---
name: "JabRefのISO 690著者フォーマッターで名前・団体名が崩れる問題と修正"
genre: "article"
url: "https://github.com/JabRef/jabref/issues/17782"
published: "2026-11-11"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/samtagon38824/status/2132690292524625964"]
fetched_at: "2026-12-26T10:57:47.395026+00:00"
---

# JabRefのISO 690著者フォーマッターで名前・団体名が崩れる問題と修正

## テーマ

- JabRefのISO 690著者フォーマッターで、著者名や波括弧で囲んだ団体名が誤って分割・整形される問題。

## 著者の主張

- issue投稿者は、フォーマッターが入力中の「and」を名前や波括弧内も含めて分割し、著者名を空白ごとに分割するため、例として「Sandra Smith」が「S y SMITH, ra」、「{Research and Development Institute}」が「{RESEARCH y DEVELOPMENT INSTITUTE}, 」になると報告。ローカル開発チェックアウトでコンパイル済みフォーマッターを直接呼び出して再現したと記載している。後続コメントでは、別の投稿者がコミット515148cのGUIでISO 690エクスポートを試し、同様の崩れを報告。issueはPR #17962で2026-12-14に完了扱いとなった。

## 裏取り・注意点

- issue本文はフォーマッターを直接呼び出した再現手順と出力例を掲載し、後続コメントにはGUIエクスポートでの再現報告がある。修正完了はissueの状態とPRへの参照で確認できるが、このissueだけから修正後の各ケースの出力や対象リリースは確定できない。投稿者の再現報告と独立した検証結果は区別して扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [JabRef issue #17782](https://github.com/JabRef/jabref/issues/17782)

## 変更履歴

- 2026-12-26: 初回登録

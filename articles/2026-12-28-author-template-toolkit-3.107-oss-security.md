---
name: "Template-Toolkit 3.107未満の脆弱性情報（oss-security投稿）"
genre: "article"
url: "https://www.openwall.com/lists/oss-security/2026/12/29/3"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "元投稿は「55件」「追加の43件」と記載しているが、今回確認したoss-security投稿の件名は「43 CVEs」。この投稿単体が裏付けるのは43件の告知であり、合計55件という数は別の一次資料では確認していない。個別の報告内容は告知者の記述で、独立した実機検証ではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138113480838549561"]
fetched_at: "2027-01-01T12:09:53.307420+00:00"
---

# Template-Toolkit 3.107未満の脆弱性情報（oss-security投稿）

## テーマ

- Template-Toolkit 3.107未満で報告された脆弱性。

## 著者の主張

- oss-securityへの投稿は、Template-Toolkit 3.107未満に関する43件のCVEを掲載し、修正版として3.107以降への更新を案内している。CVE-2026-155543については、実験的なTemplate::Stash::Contextで、リクエストデータに由来する文字列へのメンバー代入を通じて任意のPerlコードを実行され得ると説明している。投稿者の記述では、EVAL_PERLを無効にしていても影響し得る。

## 裏取り・注意点

- 一次資料の件名は「43 CVEs」で、各項目に影響版と解決策として3.107以降への更新が記載されている。入力された投稿本文にある「55件」はこの資料単体では確認できない。報告された脆弱性の説明や影響は投稿者による告知内容として扱い、独立した実機検証済みとはみなさない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- oss-security投稿「Template-Toolkit versions before 3.107 for Perl (43 CVEs)」。

## 変更履歴

- 2027-01-01: 初回登録

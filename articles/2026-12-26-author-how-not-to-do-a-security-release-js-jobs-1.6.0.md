---
name: "How Not to Do a Security Release: JS Jobs 1.6.0"
genre: "article"
url: "https://mysites.guru/blog/js-jobs-1-6-0-security-release/"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "脆弱性の評価・コード比較・ローカル検証は記事著者の報告であり、この審査では独立検証していない。記事内の説明と公開CVE記録・開発元資料の全項目照合も未実施。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137195369067118849"]
fetched_at: "2026-12-28T04:16:28.255901+00:00"
---

# How Not to Do a Security Release: JS Jobs 1.6.0

## テーマ

- Joomla向けJS Jobs 1.5.9で報告された7件のセキュリティ問題と、1.6.0での修正・更新時の確認事項。

## 著者の主張

- 著者は、1.5.9のCVデータ変更・乗っ取り、SQLインジェクション、ユーザー存在確認、反射型XSS、消去依頼の移動など7件について、1.6.0で対処されたと説明する。記事にはコード上の問題箇所と変更例、影響条件、更新後の確認項目が記載されている。著者によるローカルテストでは同じリクエストを1.5.9と1.6.0に対して試したとしている。

## 裏取り・注意点

- 記事は著者本人による技術解説と検証報告。記事記載の動作確認を独立した実測結果として扱わない。記事によれば1.6.0はJoomla 4/5/6およびPHP 8.1以降が条件で、Joomla 3向け1.6.0はない。脆弱性の深刻度は開発元ではなくCVE記録等の評価に基づく箇所があるため、対象環境と各一次資料を個別に確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://mysites.guru/blog/js-jobs-1-6-0-security-release/

## 変更履歴

- 2026-12-28: 初回登録

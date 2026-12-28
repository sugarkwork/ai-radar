---
name: "GROWI 招待 API の認可不備（GHSA-fv4h-6phg-fmv2）"
genre: "article"
url: "https://github.com/growilabs/growi/security/advisories/GHSA-fv4h-6phg-fmv2"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "悪用が疑われる事例の報告は元投稿によるもの。今回確認した公式Advisoryでは実際の悪用確認を独立に裏付けていない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137552824288579667"]
fetched_at: "2026-12-28T16:11:16.771691+00:00"
---

# GROWI 招待 API の認可不備（GHSA-fv4h-6phg-fmv2）

## テーマ

- GROWIの招待 API における認可不備と、影響を受けた可能性のあるアカウントを管理者が確認する手順。

## 著者の主張

- GROWI公式Advisoryは、ログインセッションを持つ利用者が招待 API を呼び出して自身のアカウントを有効化し、ユーザー名・氏名・パスワードを変更できたと説明している。承認待ち・停止中アカウントの有効化、読み取り専用フラグの解除、セッションが残っていた削除済みアカウントの再有効化が影響例として記載されている。対象は1.0.0から8.0.11まで、修正版は8.0.12。公式資料にはユーザー管理画面、MongoDBクエリ、登録記録、アクセスログを使った確認手順と、修正前のnginxリバースプロキシで該当パスをブロックする回避策がある。

## 裏取り・注意点

- 上記の影響、条件、修正版、確認手順、回避策はGROWI公式Advisoryの記載に基づく。同資料はv8.0.11での確認と、代表的な過去版のソースコード調査を記載している。アカウントが変更済みの場合、アップグレードだけでは元に戻らない。回避策でパスをブロックすると、招待ユーザーは登録を完了できない。Advisoryは実際の悪用を確認したとは述べておらず、悪用が疑われる事例の報告は元投稿に記載された情報として区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GROWI公式GitHub Security Advisory: https://github.com/growilabs/growi/security/advisories/GHSA-fv4h-6phg-fmv2

## 変更履歴

- 2026-12-28: 初回登録

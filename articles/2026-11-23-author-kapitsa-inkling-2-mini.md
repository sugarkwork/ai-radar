---
name: "KapitsaでInkling-2-Miniの画像入力を有効化する変更と検証手順"
genre: "article"
url: "https://reddit.com/r/LocalLLaMA/comments/1y3xbap/inkling2mini_can_now_read_images_in_kapitsa_on"
published: "2026-11-23"
flags: ["unverified"]
risk_notes: "unverified。投稿者はM5 Maxの1台での確認結果を報告しており、複数のMacでの再現性や一般的な利用環境での動作は未確認。GitHubのPR #1419は確認時点でClosedだが、投稿の説明にあるNearloopでのベータ提供状況も含め、利用者側で現状を確認すること。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125455193726767322"]
fetched_at: "2026-12-28T12:40:08.473348+00:00"
---

# KapitsaでInkling-2-Miniの画像入力を有効化する変更と検証手順

## テーマ

- KapitsaでInkling-2-Miniの画像入力を扱うためのvision tower実装と、Hugging Face参照実装との照合についての投稿。

## 著者の主張

- 投稿者は、Inkling-2-Miniのvision towerをMetalへ移植し、Hugging Face参照とのrow cosineが0.9999以上、テキスト出力は変更なしと報告している。また、M5 Maxで1400×840画像のエンコードが約0.2秒だったとしている。これらは投稿者による報告で、独立した実測ではない。

## 裏取り・注意点

- 投稿にはApple Silicon Mac向けのビルドと検証コマンドが記載されている。関連するKapitsa PR #1419の説明では、vision towerを含むチェックポイントが対象で、text-only変換やGGUF importは画像入力に対応しないとされる。PR記載の測定はM5 Maxの1環境のみで、別Macでの確認は未完了と明記されている。手順と数値は投稿者・PR作者の記述に基づき、実用性や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Reddit投稿](https://www.reddit.com/r/LocalLLaMA/comments/1y3xbap/inkling2mini_can_now_read_images_in_kapitsa_on/) ／ [Kapitsa PR #1419](https://github.com/nace-ai/kapitsa/pull/1419)

## 変更履歴

- 2026-12-28: 初回登録

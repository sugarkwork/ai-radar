---
name: "人気音声合成AI「Kokoro」のHugging Face公開アカウントが乗っ取り可能な状態に"
genre: "article"
url: "https://cyber.nexsight.co/articles/2026/11/18/kokoro-huggingface-account-takeover-weight-poisoning-2026-11-18/"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "unverified。重み変更による出力変化と87秒という所要時間は研究者の報告。あらゆる検査を回避できるとの一般化や、改ざん版の公開・利用者への被害は確認できない。実用・再現性未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NEXSIGHTNEWS/status/2122884975989006392"]
fetched_at: "2026-12-23T10:43:02.038802+00:00"
---

# 人気音声合成AI「Kokoro」のHugging Face公開アカウントが乗っ取り可能な状態に

## テーマ

- Kokoroの公開者アカウントをめぐる研究報告と、モデル配布経路の信頼性。更新時には承認済みのコミットを指定し、取得ファイルのハッシュを記録済みの値と照合する。

## 著者の主張

- 編集部はAlon Hertz氏の報告を紹介し、失効したドメインに関連するアカウントの回復経路と、モデル重みの変更による音声出力の変化を説明する。研究者は改ざん重みを公開しなかったとしている。

## 裏取り・注意点

- Hugging Faceの公式文書はコミットハッシュによる取得版の指定を説明している。固定は取得版の変動を防ぐが、その版の安全性を保証しない。記事の月間ダウンロード数は時点依存で、被害者数を示さない。検査回避の範囲や実際の第三者被害は独立確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事はNEXSIGHT CYBER WIRE編集部。研究報告原文：https://medium.com/@alonhertz1/one-click-from-180-million-downloads-taking-over-the-hugging-face-account-behind-an-ai-model-ac61c16305b7
モデルカード：https://huggingface.co/hexgrad/Kokoro-82M
取得手順：https://huggingface.co/docs/huggingface_hub/guides/download

## 変更履歴

- 2026-12-23: 初回登録

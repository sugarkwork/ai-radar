---
name: "AI エージェントをもっと賢く、速く、安くするために Microsoft Foundry でできること"
genre: "article"
url: "https://zenn.dev/microsoft/articles/3890b1673ce0de"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "記事の推奨や効果説明は著者の記述であり、独立した性能測定結果ではない。Foundry Memory は Microsoft Learn でプレビュー扱い。自環境での実用性・再現性は未確認で、記事が説明する効果も利用モデル、構成、評価条件によって変わり得る。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137227015791223158"]
fetched_at: "2026-12-28T02:34:19.702464+00:00"
---

# AI エージェントをもっと賢く、速く、安くするために Microsoft Foundry でできること

## テーマ

- Microsoft Foundry を用いた AI エージェントの品質・応答時間・コストの最適化。入力、モデル、推論、出力、ワークフローの各段階を見直す方法をまとめた技術解説。

## 著者の主張

- 著者は、同じモデルでもコンテキストの選択、モデル振り分け、推論量、処理の並列化などの設計で品質・応答時間・コストが変わると説明する。Foundry IQ とエージェントを組み合わせる場合は Extractive Data を推奨し、Memory は必要な種類に絞り、scope と TTL を設計する例を示す。Prompt、推論設定、Prompt Caching などの変更は評価データで検証し、品質・時間・費用を比較する方針を紹介している。

## 裏取り・注意点

- Microsoft Learn の Foundry IQ FAQ は、多くのシナリオで Answer Synthesis より Extractive Data を使うこと、Extractive Data がエージェント側で推論に使える生のコンテンツを返すことを説明している。Memory の公式資料では User Profile Memory、Chat Summary Memory、Procedural Memory が既定で有効とされ、REST リファレンスでは default_ttl_seconds の既定値 0 が有効期限なしを意味すると確認できる。これらはサービス仕様の裏付けであり、記事に記載された遅延・費用・回答品質への効果を独立に実測したものではない。Memory は公式資料上プレビュー。記事中の自作評価データセットによる検証手順も、著者の推奨として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日: https://zenn.dev/microsoft/articles/3890b1673ce0de
Foundry IQ FAQ: https://learn.microsoft.com/ja-jp/azure/foundry/agents/concepts/foundry-iq-faq
Foundry Agent Service のメモリ: https://learn.microsoft.com/ja-jp/azure/foundry/agents/concepts/what-is-memory
メモリストア作成 REST リファレンス: https://learn.microsoft.com/ja-jp/azure/foundry/reference/rest/create-memory-store

## 変更履歴

- 2026-12-28: 初回登録

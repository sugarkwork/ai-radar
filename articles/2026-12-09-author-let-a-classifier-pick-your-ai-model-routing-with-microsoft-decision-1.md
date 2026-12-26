---
name: "Let a classifier pick your AI model: routing with Microsoft Decision-1"
genre: "article"
url: "https://dev.to/expecho/let-a-classifier-pick-your-llm-model-routing-with-microsoft-decision-1-l85"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "unverified: 記事内のAgent42実装や分類精度・遅延・費用対効果は独立検証していない。記事が示す遅延や効果は著者の報告・説明であり、再現性や実環境での有効性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Peter_Bons/status/2133137889957409224"]
fetched_at: "2026-12-26T02:52:22.672686+00:00"
---

# Let a classifier pick your AI model: routing with Microsoft Decision-1

## テーマ

- Microsoft Decision-1のような選択肢別に確率を返す分類モデルを使い、チャットの各ターンに適したLLMを選ぶルーティング設計。

## 著者の主張

- 著者は、分類器に候補モデルを直接選ばせる前に能力条件で候補を絞り、「判断できない」選択肢を設け、現在のモデルから切り替える際は確率の下限と差分を要求する設計を提示している。また、ルーターの失敗時は現在のモデルを維持し、画像生成への選択はそのターンだけにする方式を紹介。コストや性能改善に関する記述は著者の説明で、独立した実測結果ではない。

## 裏取り・注意点

- 記事本文に、System One形式のリクエスト例、C#の候補フィルター・選択・失敗処理・Agent Frameworkへの適用例が掲載されている。記事に記載された閾値例はチャットで0.60と現行モデル比0.25、画像生成で0.80。これらは著者の実装例であり、一般に最適な値とは確認されていない。記事の遅延値・価格・性能効果も著者の報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Peter Bons, DEV Community（記事本文・公開日）](https://dev.to/expecho/let-a-classifier-pick-your-llm-model-routing-with-microsoft-decision-1-l85)

## 変更履歴

- 2026-12-26: 初回登録

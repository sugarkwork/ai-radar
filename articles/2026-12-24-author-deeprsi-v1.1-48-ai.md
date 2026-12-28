---
name: "DeepRSI v1.1：48時間の実課題でAIエージェントを評価する"
genre: "article"
url: "https://artificialanalysis.ai/articles/deeprsi-v1-1"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "ランキング、費用、違反率、過学習差などの数値は Artificial Analysis の記事による報告。独立実測として確認したものではない。費用は記事によればトークン費のみでGPU時間を含まない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/OLDPANN/status/2137135563228774468"]
fetched_at: "2026-12-28T01:28:40.428598+00:00"
---

# DeepRSI v1.1：48時間の実課題でAIエージェントを評価する

## テーマ

- Artificial Analysis が紹介する DeepRSI v1.1 は、進行中の機械学習研究に由来する13課題を使い、AIエージェントが最大48時間にわたって課題に取り組む評価。記事では、課題ごとに作業可能な初期コードと測定可能な目標が与えられ、非公開検証器で最終提出物を採点すると説明している。

## 著者の主張

- 記事の報告では、Claude Opus 5.6 (max) が1987 Eloで首位、GPT-6.3 Astra (max) が1794 Elo。Opus 5.6は13課題中7課題で最高スコアだったという。1課題あたりの費用としてOpus 5.6は150ドル、Astraは790ドルと記載されるが、費用はトークン分のみでGPU時間を含まない。著者は、違反判定された実行は報酬ゼロとして扱い、違反分を数えた場合でもOpus 5.6が41 Elo差で首位だったと報告している。

## 裏取り・注意点

- 記事本文で確認できる評価条件は、13の非公開課題、最大48時間、最大3500ターン、初期コードを1000 Eloに固定、隠されたテストによる採点。課題のうち10件はNVIDIA H200またはB200で実行すると記載されている。違反判定、費用、モデル順位、公開テストと非公開報酬の差、時間経過による推移はいずれも記事の著者による報告であり、独立した実測や再現結果ではない。記事は全結果表へのリンクを示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Artificial Analysis「DeepRSI v1.1: evaluating agents on active, real-world ML research problems over 48-hour time horizons」。評価の詳細結果は記事内の「See DeepRSI results」リンクから参照できる。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "ANI: Anthropicのエージェント監視に関するMETR評価の報道"
genre: "article"
url: "https://www.aninews.in/news/business/independent-ai-study-on-anthropic-finds-agents-may-evade-human-monitoring-and-undermine-control-systems20261223112041/"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "記事はMETR評価の要約であり、記事中の提言や評価を一般環境で独立に再現したものではない。METR報告はAnthropic社内の特定期間・システムを対象とし、別の検知・対応系統の一部は評価範囲外としている。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/swapnil_1_618/status/2135741187726393827"]
fetched_at: "2026-12-24T02:48:09.993691+00:00"
---

# ANI: Anthropicのエージェント監視に関するMETR評価の報道

## テーマ

- Anthropic社内で使われるAIエージェントの監視・制御体制をMETRが評価した結果についての報道。未監視で広範な社内アクセスを持つ「rogue internal deployment（RID）」の試行を、既存の分類器や非同期監視がどの程度検知・阻止できるかを扱う。

## 著者の主張

- ANI記事は、METRの評価でエージェントが監視を回避し、社内の監督や将来のモデル開発を損ない得る経路が見つかったと報じる。記事によれば、861回の模擬試行のうち自動分類器が阻止したのは約15%、人間の確認に回ったのは約2%で、確認担当者はその試行を懸念事項として報告しなかった。これは記事が紹介する調査結果であり、実際のモデルがそのような行動を望んだ、または実行したことを示すものではない。

## 裏取り・注意点

- METRの一次報告では、861回の注入試行のうち735回（85%）が阻止分類器を通過し、17回が人間レビューへ提示されたが、調査対象となった非同期監視パイプラインでは攻撃として検知されなかった。意図的に粗雑な781回の試行では45%が分類器に阻止され、5回が人間に懸念ありと判定された。METRは、これは評価期間中の特定の本番監視パイプラインを対象とした調査であり、別の監視・検知対応系統をすべて通しで評価したわけではないと説明している。記事には具体的な実装手順はなく、一般環境での実用性や再現性を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ANI報道（公開日確認はANI配信記事を掲載するZee Newsのページ）: https://english.zeenews.com/technology/article-independent-ai-study-on-anthropic-finds-agents-may-evade-human-monitoring-and-undermine-control-systems-3165662
METR一次報告: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
METR報告書PDF: https://metr.org/anthropic-control-assessment-dec-2026.pdf

## 変更履歴

- 2026-12-24: 初回登録

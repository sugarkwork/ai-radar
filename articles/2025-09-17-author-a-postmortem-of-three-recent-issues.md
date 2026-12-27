---
name: "A postmortem of three recent issues"
genre: "article"
url: "https://www.anthropic.com/research/a-postmortem-of-three-recent-issues"
published: "2025-09-17"
flags: ["unverified"]
risk_notes: "投稿文にある「2026年4月23日のClaude Code品質報告」と、指定された記事は別資料。指定記事の公開日は2025年9月17日で、2025年8〜9月のClaudeインフラ障害を扱う。投稿文の2026年の主張の根拠としては扱わない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Pa3ck3/status/2131275967679045896"]
fetched_at: "2026-12-27T19:53:12.020815+00:00"
---

# A postmortem of three recent issues

## テーマ

- Claudeの応答品質を低下させた3件のインフラ障害について、発生原因、影響、検出と修正の経緯をAnthropicが説明するポストモーテム。

## 著者の主張

- Anthropicは、2025年8月から9月初めに応答品質が断続的に低下した原因をインフラの不具合と説明し、需要・時間帯・サーバー負荷を理由に意図的にモデル品質を下げたものではないと述べている。記事は、コンテキスト長に関するルーティング誤り、TPUサーバーの設定による出力破損、XLA:TPUのapproximate top-kに関係する不具合を挙げ、修正と評価体制の変更を説明する。

## 裏取り・注意点

- 指定されたAnthropic公式記事本文で、公開日と障害の説明を確認した。記事には、Sonnet 4の誤ルーティングが最悪時に対象リクエストの16%に及んだこと、出力破損の例、Haiku 3.5で確認された不具合などが記載されている。原因・影響率・修正状況はAnthropic自身の報告であり、独立した実測結果ではない。投稿文が言及する2026年4月のClaude Code変更とは別の報告である。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Anthropic公式ポストモーテム](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues)

## 変更履歴

- 2026-12-27: 初回登録

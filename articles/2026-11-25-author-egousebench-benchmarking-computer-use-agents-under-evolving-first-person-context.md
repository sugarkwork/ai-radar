---
name: "EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts"
genre: "article"
url: "https://arxiv.org/abs/2611.34466"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "評価結果は論文著者の報告であり、独立再現や実運用での有効性はここでは確認していない。投稿文にある個別モデル名とスコアは今回開いたarXiv要約で確認できなかったため、登録内容には含めない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126383051299082658"]
fetched_at: "2027-01-01T23:10:01.246672+00:00"
---

# EgoUseBench: Benchmarking Computer-Use Agents under Evolving First-Person Contexts

## テーマ

- 一人称視点の観察と変化するユーザー意図を伴う状況で、コンピュータ操作エージェントがタスクを適切に実行できるかを評価するベンチマーク EgoUseBench。

## 著者の主張

- 著者らは、Computer-Use（明示的な指示のみ）、Offline Ego Use（実行前に録画済みの一人称コンテキストを提示）、Online Ego Use（実行中も観察が継続し、意図が変化）の3設定で693タスクを構成したと報告している。素材は実世界の一人称録画74時間超に基づく。要件の改訂をGraft、新しい一人称観察をRefresh、曖昧さ解消のための情報要求をClarifyとして分類。論文要約では、Online Ego Useの平均成功率がComputer-Useより26.3%低いと報告されている。

## 裏取り・注意点

- 上記のベンチマーク構成と平均差はarXiv論文の要約で確認した著者報告であり、独立した実測ではない。投稿文に記載された個別モデル別スコアは今回確認した一次資料の要約には見当たらず、ここでは採用していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。初版提出日は2026-11-25、現行表示版はv2（2026-11-26改訂）。

## 変更履歴

- 2027-01-02: 初回登録

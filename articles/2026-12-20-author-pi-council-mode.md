---
name: "Piのcouncil-modeで行う対抗レビューの運用例"
genre: "article"
url: "https://reddit.com/r/LocalLLaMA/comments/1yotb71/we_live_in_the_future"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "モデル同士の検証で誤りを発見できるという効果や、投稿者が挙げるモデルの評価は投稿者の報告であり、独立した性能検証は確認できていません。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/ai_hakase_/status/2134595671818706967"]
fetched_at: "2026-12-21T01:57:40.708476+00:00"
---

# Piのcouncil-modeで行う対抗レビューの運用例

## テーマ

- Piでpi-subagentsのcouncil-modeを使い、複数モデルに独立分析と相互レビューをさせる投稿者の運用例。

## 著者の主張

- 投稿者は、複数モデルを使った議論で互いの作業を確認し、問題点や誤りを見つけられると述べています。また、3〜5人のcouncilが最適に機能すると勧めています。いずれも投稿者の経験に基づく記述です。

## 裏取り・注意点

- 投稿者のコメントにある手順は、Piで利用モデルを設定し、オーケストレーターにcouncil-modeを有効化させ、councilメンバーを選びます。2パスの依頼では、Pass 1で各メンバーが独立分析し、Pass 2で互いの分析を検討して合意を目指し、合意に至らなければPass 3へ進みます。最後に合意レポートを指定のMarkdownファイルへ出力するよう依頼しています。投稿者はTolaria MCP Knowledge Baseをpi-mcp経由で利用する例も記載しています。公式pi-subagents READMEでも、パッケージにcouncil-modeが含まれることと、Pi向け拡張であることを確認しました。記事に記載された個別のモデル構成、実用性、相互検証の効果は独立確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・投稿者コメント: https://reddit.com/r/LocalLLaMA/comments/1yotb71/we_live_in_the_future
公式リポジトリREADME: https://github.com/nicobailon/pi-subagents/blob/main/README.md

## 変更履歴

- 2026-12-21: 初回登録

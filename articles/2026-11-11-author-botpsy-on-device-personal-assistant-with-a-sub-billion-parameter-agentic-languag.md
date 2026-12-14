---
name: "BotPsy: On-Device Personal Assistant with a Sub-Billion-Parameter Agentic Language Model"
genre: "article"
url: "https://huggingface.co/blog/qvac/botpsy"
published: "2026-11-11"
flags: ["unverified"]
risk_notes: "ベンチマーク値とモデルの効果は記事著者による報告で、今回独立に再現・実測していない。記事は英語を推奨し、中国語・フランス語・ヒンディー語・イタリア語・ポルトガル語・ロシア語・スペイン語で評価したと記載。日本語の対応は記事で確認できない。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/ai_hakase_/status/2121501642046546368"]
fetched_at: "2026-12-14T00:33:17.491709+00:00"
---

# BotPsy: On-Device Personal Assistant with a Sub-Billion-Parameter Agentic Language Model

## テーマ

- Tether AI Researchによる、Qwen3.5-0.8Bをベースにした0.8Bパラメータのツール呼び出し・エージェント向けモデルBotPsyの紹介記事。記事は、モデルの学習方法、ベンチマーク、用途と制限を扱う。

## 著者の主張

- 著者は、教師あり微調整、複数教師によるオンポリシー蒸留、2段階の強化学習という4段階で事後学習したと説明する。著者報告の評価では、6つのツール使用・エージェント系ベンチマークのうち5つで比較対象モデル中の最高値を記録した一方、検索や複雑な情報検索を弱点として挙げている。これらは記事内で著者が報告した結果。

## 裏取り・注意点

- 記事では英語を推奨し、追加で中国語、フランス語、ヒンディー語、イタリア語、ポルトガル語、ロシア語、スペイン語の評価に触れている。ヒンディー語とロシア語は相対的に低成績と報告。日本語の対応は記事から確認できない。著者は高リスク判断や金銭・個人情報・健康などの用途を意図していないと記す。ベンチマークと効果は著者の報告であり、独立再現ではない。

対応言語: 記事が評価対象として挙げる言語は英語、中国語、フランス語、ヒンディー語、イタリア語、ポルトガル語、ロシア語、スペイン語。英語を推奨。低リソース言語の成績は一様ではなく、特にヒンディー語とロシア語で低いと著者が報告。（出典: https://huggingface.co/blog/qvac/botpsy）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [BotPsy: On-Device Personal Assistant with a Sub-Billion-Parameter Agentic Language Model](https://huggingface.co/blog/qvac/botpsy)（Tether AI Research、2026-11-11）。

## 変更履歴

- 2026-12-14: 初回登録

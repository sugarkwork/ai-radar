---
name: "Hacker News Sentiment Towards Coding Harnesses"
genre: "article"
url: "https://www.agenticcodingweekly.com/p/hacker-news-sentiment-towards-coding-harnesses"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "対象はHacker News上のコメントであり、著者自身も世界全体の市場シェアとは区別している。コメント選別・LLMによる分類には誤りの可能性があり、著者は理由別分類を概算として扱い、モデル間で共通する誤りは検出できないと記している。乗り換え数にも検討中・伝聞の記述を数えた可能性がある。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/TiagerBao/status/2138041110803120196"]
fetched_at: "2026-12-30T19:09:48.385411+00:00"
---

# Hacker News Sentiment Towards Coding Harnesses

## テーマ

- Hacker Newsの2025年から2026年12月23日までのコメントを分析し、Claude Code、Codex、Cursor、GitHub Copilot、OpenCode、Piなどのコーディングハーネスについて、感情、利用言及、乗り換えを集計した記事。

## 著者の主張

- 著者の集計では、Claude Codeのネット感情スコアは2025年の+19から2026年後半の-5に低下し、好意的な言及も減少した。2026年後半の利用言及ではClaude Codeが31%、Codexが23%で、Claude Code利用者のうちCodexも言及した割合は16%だったという。2年間の乗り換え言及はClaude CodeからCodexが161件、逆方向が31件と報告。これらは著者のHNコメント分析の結果で、他の利用者集団に一般化できる市場シェアの測定ではない。

## 裏取り・注意点

- 記事は約700万件のHNコメントから候補を抽出し、曖昧な名称の一致を除外して101,756件を分析対象にしたと説明する。全件をGPT-6 Lunaで分類し、26,868件をGPT-6.2 Solでも再分類して調整。感情分類のモデル間一致は84%と記載され、理由別の内訳は概算として扱うよう注意を促している。信頼区間はスレッド単位の1,000回ブートストラップで算出。乗り換え数には検討中や伝聞の記述が入ることがあり、両モデルに共通する誤りは除けないと著者が明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と「About the data」節：https://www.agenticcodingweekly.com/p/hacker-news-sentiment-towards-coding-harnesses

## 変更履歴

- 2026-12-30: 初回登録

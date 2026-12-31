---
name: "Claude Codeの作業を途中で止め、別エージェントに引き継いだ比較報告"
genre: "article"
url: "https://www.reddit.com/r/AI_Agents/comments/1ywwzvt/i_killed_claude_code_in_the_middle_of_a_job_today/"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "記載された実行時間や結果は投稿者による報告であり、独立した再現・実測ではない。投稿者自身が試行条件は簡単で、各モデルの初回実行は1回ずつだったとし、後の追試ではGrokの初回結果が再現しなかったと訂正している。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/twryunosuke/status/2138480841609376079"]
fetched_at: "2026-12-31T09:39:39.534697+00:00"
---

# Claude Codeの作業を途中で止め、別エージェントに引き継いだ比較報告

## テーマ

- 作業中にAIエージェントを停止した場合の引き継ぎと、複数モデルによるログ集計結果の比較。

## 著者の主張

- 投稿者はClaude Codeで約80GBのログを調べていた作業を13分後に停止し、同じフォルダーをCodex・Gemini・Grokに渡したと報告。3モデルとも投稿者が事前に用意したチェックを通過した一方、Claude Codeの進捗メモは空だったという。投稿者は初回の集計漏れ検出数を追記後に訂正し、3回の結果としてCodexが0・0・0件、Geminiが3・1・2件、Grokが21・1・1件だったと記載している。

## 裏取り・注意点

- 確認できたのは投稿本文に記載された投稿者自身の報告。独立した再現試験ではない。投稿者は試行を簡単な条件と説明し、初回は各モデル1回ずつだったと明記。追試ではGrokの初回結果が再現しなかったため、モデル間の性能差や引き継ぎの一般的な有効性を示す結果として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿「I killed Claude Code in the middle of a job today. Its note for the next agent was empty.」 https://www.reddit.com/r/AI_Agents/comments/1ywwzvt/i_killed_claude_code_in_the_middle_of_a_job_today/

## 変更履歴

- 2026-12-31: 初回登録

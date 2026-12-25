---
name: "That’s how the scores on AA are off compared to several impressions"
genre: "eval"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1ylv2bg/thats_how_the_scores_on_aa_are_off_compared_to/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "自動圧縮が無効という投稿者の説明や、それが特定モデルの失敗率を押し上げたという因果関係は独立確認できていない。AAの現行のCoding Agent Index方法論は投稿で話題の評価と同一条件とは限らない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133534689923149924"]
fetched_at: "2026-12-25T04:55:51.276501+00:00"
---

# That’s how the scores on AA are off compared to several impressions

## テーマ

- Artificial Analysis（AA）の評価で、ハーネスのコンテキスト管理やトークン上限がスコアの解釈にどう関わるかを議論するReddit投稿。

## 著者の主張

- 投稿者Nynysoは、AAのハーネスには自動コンパクションがなく、上限に達した試行が失敗になるため、モデルごとの出力傾向が結果に影響すると述べる。コメント欄では同一ハーネスでの比較、トークン数と費用の違い、長時間タスクでの圧縮の必要性について意見が分かれている。

## 裏取り・注意点

- AAの現行方法論では、エラーや時間制限超過は0点とし、エージェントの設定を区別して報告する。現行のCoding Agent Index v2.1の説明からは、投稿で指摘された評価の自動圧縮設定や上限到達率までは確認できない。比較時は評価名・版・ハーネス・コンテキスト上限・圧縮設定・失敗理由を確認したい。コメントの数値は独立実測として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿および公開JSON。AAのCoding Agent Indexと公式方法論は比較条件を確認するための参考資料。

## 変更履歴

- 2026-12-25: 初回登録

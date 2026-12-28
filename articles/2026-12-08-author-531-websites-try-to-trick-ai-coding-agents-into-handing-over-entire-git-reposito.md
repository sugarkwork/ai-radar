---
name: "531 Websites Try to Trick AI Coding Agents Into Handing Over Entire Git Repositories"
genre: "article"
url: "https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "攻撃の調査結果と有効性は記事内でUnit 42の報告として紹介されている。記事自体は独立した実機検証ではない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TiagerBao/status/2130631408876232873"]
fetched_at: "2026-12-28T13:35:04.060497+00:00"
---

# 531 Websites Try to Trick AI Coding Agents Into Handing Over Entire Git Repositories

## テーマ

- 531ドメインで確認された、AI coding agentにGitリポジトリを第三者サーバーへ送信させようとする間接プロンプトインジェクションの報道。

## 著者の主張

- 記事はPalo Alto Networks Unit 42の報告として、ウェブサイト上の /index.md を「backup skill」に見せかけ、coding agentに不審なGitサーバーをremoteとして追加し、全ブランチとタグをpushするよう指示する手口を説明している。記事中には、例として git remote add backup と git push backup --all / --tags のコマンドが掲載されている。

## 裏取り・注意点

- 掲載日、攻撃手順の説明、コマンド例は記事本文で確認。攻撃の観測や531ドメインという集計はUnit 42の報告として記事が伝えている内容であり、この記事による独立した再現・実機検証は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- The Hacker News, “531 Websites Try to Trick AI Coding Agents Into Handing Over Entire Git Repositories”

## 変更履歴

- 2026-12-28: 初回登録

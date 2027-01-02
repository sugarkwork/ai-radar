---
name: "FRIDAY Claude Code news, 1 January 2027: a hidden check in Claude Desktop, chat titles sent to a vendor and the January deadlines"
genre: "article"
url: "https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2027-01-01/?lang=en"
published: "2027-01-01"
flags: ["unverified"]
risk_notes: "記事中の変更予定と設定手順は記載された一次資料で確認できるが、記事執筆者による独立実測ではない。実環境での再現性は未確認。記事の実用性や各環境での影響は利用条件により異なる。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/TiagerBao/status/2139165533014823211"]
fetched_at: "2027-01-02T10:20:06.414459+00:00"
---

# FRIDAY Claude Code news, 1 January 2027: a hidden check in Claude Desktop, chat titles sent to a vendor and the January deadlines

## テーマ

- Claude Codeの年始の期限と設定変更を整理した記事。/advisorの終了と継続方法、プロキシで許可するAPIパス、Team・EnterpriseにおけるMCP Skillsの既定動作と無効化方法、/fastの変更を扱う。

## 著者の主張

- 著者は、投稿にある変更点として、利用枠の倍増終了、1月5日の/ advisor終了、/v1/messages配下へのリクエスト、1月21日のMCP Skills既定有効化を記事内で案内している。/advisorを継続するにはClaude Code 2.1.353以降とCLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1が必要とし、プロキシには/v1/messagesで始まるパスを許可するよう説明。MCP Skillsを無効のままにする場合は、Connectors側の設定とmanaged settingsのdisableDirectMcpSkills=trueの両方を案内する。/fastを作業中にオフにした場合の反映についても記載。

## 裏取り・注意点

- 記事本文では公開日を2027-01-01と確認。本文の期限一覧は利用枠倍増が1月3日16時PT（1月4日00:00 UTC、北京時間8時）に終了、/advisorは1月5日から終了、プロキシ関連変更は1月5日以降、Team・EnterpriseのMCP Skills既定有効化は1月21日としている。Anthropic公式Advisor文書は1月5日の終了と、2.1.353以降で環境変数を設定して再起動する方法を記載。記事は自ら、公式資料等に照らして確認した内容と、機能ごとの独立テストはしていないことを明記している。記事の説明を実機で再現した結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2027-01-01/?lang=en
Anthropic公式Advisor文書: https://code.claude.com/docs/en/advisor
AnthropicのAdvisor終了告知: https://claude.com/changelog/claude-code-advisor-turns-off-by-default
Anthropic公式Fast mode文書: https://code.claude.com/docs/en/fast-mode
Anthropic公式Settings reference: https://code.claude.com/docs/en/settings-reference

## 変更履歴

- 2027-01-02: 初回登録

---
name: "毎月6,000 AI Agentsを捌くためにキーボードを捨てた話"
genre: "article"
url: "https://zenn.dev/andoshin11/articles/ba68b39ef9a8ce"
published: "2026-11-17"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:49:12.243615+00:00"
---

# 毎月6,000 AI Agentsを捌くためにキーボードを捨てた話

## テーマ

- Orca ADE、Git worktree、Claude Code、Codexを使った並列開発の進捗可視化と指示入力の省力化。記事として採用。実用性・再現性は独立検証未実施（unverified）。

## 著者の主張

- Andy氏は月約6,000セッションを運用したと報告。Claude CodeのタスクをCLAUDE.mdの指示で記録させ、~/.claude/tasks配下のJSONをOrca Pluginのworkerで監視する。質問待ちはorca workspace ps --jsonのwaitingとAskUserQuestionを確認し、セッションJSONL末尾からinput.questionsを抽出する。次の作業をnextコードブロック内のJSONで提案させ、選択した指示をorca terminal sendで送る構成を紹介している。

## 裏取り・注意点

- 記事には設定プロンプトと抽出手順が掲載されている。モバイル連携はMac上のdaemon、Tailscale、GET /status.json、POST /next、APNs、WatchConnectivityを使った著者独自の構成。認証プロトコルの安全性は未確認。月6,000セッションや生産性約100倍は著者の報告で、比較条件や独立測定は示されていない。記事中の独自実装がすべて公開されているとは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Andy「毎月6,000 AI Agentsを捌くためにキーボードを捨てた話」Zenn、2026-11-17。https://zenn.dev/andoshin11/articles/ba68b39ef9a8ce

## 変更履歴

- 2026-12-23: 初回登録

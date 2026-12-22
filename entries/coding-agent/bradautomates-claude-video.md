---
name: "Watch（claude-video）"
genre: "coding-agent"
url: "https://github.com/bradautomates/claude-video"
repo: "bradautomates/claude-video"
stars: 24147
forks: 2687
open_issues: 241
size_kb: 366
language: "Python"
created: "2026-04-24"
updated: "2026-09-25"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 12
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2122581753449845217"]
fetched_at: "2026-12-22T16:07:55.395480+00:00"
---

# Watch（claude-video）

## 出来ること

- 公式READMEは、動画URLまたはローカルファイルをタイムスタンプ付きフレームと文字起こしに変換し、エージェントに動画の根拠を渡すツールとして説明している。字幕があれば先に利用し、字幕がない動画には任意でローカルWhisperXまたはGroq/OpenAIによる文字起こしを使うとしている。最初の動画の手順では、短い動画を含むフォルダをエージェントのプロジェクトとして開き、watch skillに動画の要約をタイムスタンプ付きで依頼する。これらはREADME上の機能説明で、独立実測ではない。

## 目的・背景

- 動画の内容をエージェントが参照できるようにし、映像と音声について質問・要約できるようにする用途としてREADMEに記載されている。

## 依存関係

- ローカル処理ではPython 3.10以上、FFmpeg/ffprobe、現行のyt-dlpが必要とREADMEに記載されている。YouTubeでは対応するJavaScriptランタイム/EJS設定も必要。スキルの導入だけではこれらのプログラムは同梱されない。

## 実行条件

- READMEではClaude DesktopのCodeセッション、Claude Code（VS Codeまたはターミナル）、Codex、その他のAgent Skillsホストでの利用手順を案内している。Claude ChatおよびCoworkでは動作しないと明記されている。Gemini経由の手順ではGoogle AI StudioのAPIキーを使い、動画全体をGoogleに渡すと説明されている。ローカルファイルは回答後に削除されるとの記載もあるが、いずれもREADMEの説明であり独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexでは、メッセージ欄に `Use $skill-installer to install the watch skill from: https://github.com/bradautomates/claude-video/tree/main/skills/watch` と入力し、導入完了後に新しいターンまたはセッションでwatchを使うよう依頼する手順がREADMEにある。Claude Codeのターミナルではセッション内で `/plugin marketplace add bradautomates/claude-video`、続けて `/plugin install watch@claude-video` を入力する。通常のターミナルでは `claude plugin marketplace add bradautomates/claude-video`、`claude plugin install watch@claude-video` を実行する。導入後の例として、動画入りフォルダを開き、watch skillに動画の可視内容をタイムスタンプ付きで要約するよう依頼する手順が示されている。

## 変更履歴

- 2026-12-22: 初回登録

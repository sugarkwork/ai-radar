---
name: "AI Usage / 残量"
genre: "other"
url: "https://github.com/FURUYAN1234/codex-usage-overlay"
repo: "FURUYAN1234/codex-usage-overlay"
license: "unknown"
stars: 0
language: "JavaScript"
created: "2026-10-20"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 19
size_kb: 5619
archived: false
flags: ["unverified"]
risk_notes: "README上でライセンスと素材・コードの利用条件を確認できません。投稿本文にある漫画制作エコシステムの説明は、このリポジトリの内容と一致しません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:31:06.487897+00:00"
---

# AI Usage / 残量

## 出来ること

- Codex、Antigravity、Muse Code、Claudeの利用枠やリセット時刻、Codexのクレジット残高をWindowsの小型ウィンドウで表示します。サービスの折りたたみ・並べ替え、小型HUD表示、トレイの残量表示にも対応するとREADMEは説明しています。

## 目的・背景

- 複数サービスの利用枠とリセット予定をまとめて確認するためのWindowsオーバーレイです。

## 依存関係

- Codexはログイン済みのCodex DesktopまたはCodex CLI、Antigravityはログイン済みのGoogle Antigravity CLI（agy）、Muse CodeはMuse Codeプランを前提とします。Claude連携にはClaude Code CLI v2.1.80以上とstatusLineの有効化が必要です。

## 実行条件

- READMEはWindows向けと記載しています。Claudeの残量連携はClaude有料プラン（Pro / Max / Ultra）およびターミナル版Claude Code CLIの利用が条件です。Muse Codeの取得経路はWindowsまたはWSL Ubuntuと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude連携は、Claudeカードから「連携を設定」を選び、ターミナルでClaude Codeを起動します。初回は作業フォルダーの信頼確認に応答し、短いメッセージを送ると、CLIのstatusLineを通じて残量とリセット時刻が反映されるとREADMEにあります。

## 変更履歴

- 2026-12-26: 初回登録

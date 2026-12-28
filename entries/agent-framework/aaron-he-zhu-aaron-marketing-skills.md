---
name: "Aaron Marketing Skills"
genre: "agent-framework"
url: "https://github.com/aaron-he-zhu/aaron-marketing-skills"
repo: "aaron-he-zhu/aaron-marketing-skills"
license: "Apache-2.0"
stars: 3327
language: "Python"
created: "2025-12-18"
updated: "2026-12-28"
forks: 430
open_issues: 12
commits_30d: 69
commit_cadence: "daily"
commits_90d: 100
size_kb: 10789
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: The source post describes a five-person content team; the target repository README describes an eight-bot AI Staff roster (seven specialists plus a chief) and says Grok setup is semi-manual with no bulk import. The repository does not substantiate the post's five-person configuration. The repository documents an eight-bot setup, while the source post describes five teammates. The README also says Grok setup is semi-manual and has no bulk import. Practical operation and reproducibility have not been independently verified."
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NikiKovalenko/status/2130812178018054201"]
fetched_at: "2026-12-28T08:38:28.178198+00:00"
---

# Aaron Marketing Skills

## 出来ること

- READMEでは、120のマーケティングスキルを7分野に分け、プラグイン、70以上のホスト向けポータブルスキル、またはGrok Bot・Hermes Bot Mode向けの8ボット構成で利用できると説明されています。領域はナラティブ、SEO/GEO、ソーシャル、メール、有料広告、インフルエンサー、ローンチです。

## 目的・背景

- マーケティング業務向けのAIエージェントスキル集として公開されています。投稿は5人の非人間チームとして紹介していますが、READMEにある構成は7専門ボットとchiefを合わせた8ボットです。

## 依存関係

- READMEはスキルとコマンドがプレーンなMarkdownで、フック、検証、採点、レジストリイベント、コネクター、CI用のランタイムは小規模なBash/Python標準ライブラリと記載しています。pipは不要とされています。

## 実行条件

- README記載の導入先はClaude Code、Codex、Cursor、OpenCode、Antigravity、Gemini CLI、Copilot CLI、OpenClaw、Hermesなどです。Grok Botではボットカード等を使った半手動設定で、一括インポートはないとされています。Hermesは各ボットのプロファイルを配布し、`hermes profile install <url> --alias` で導入する手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応ホストでは `npx skills add aaron-he-zhu/aaron-marketing-skills` を実行します。Claude Codeでは `/plugin marketplace add aaron-he-zhu/aaron-marketing-skills` の後に `/plugin install aaron-marketing@aaron` を実行します。Grok Botの8ボット構成はREADME記載の生成コマンド `python3 scripts/generate-bot-projections.py --output /private/path/aaron-bot-roster` を使い、続けて `grok/bot-cards.md` と `grok/setup-checklist.md` に沿って設定します。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "ContentSkills"
genre: "video-gen"
url: "https://github.com/blotato/contentskills"
repo: "blotato/contentskills"
license: "MIT"
stars: 1076
language: "JavaScript"
created: "2026-11-21"
updated: "2026-12-22"
forks: 270
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 71722
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2135808910883987631"]
fetched_at: "2026-12-24T17:28:01.845045+00:00"
---

# ContentSkills

## 出来ること

- AIエージェントを使って縦型動画を作成・編集し、Webアプリでライブプレビューを確認できます。ストーリーボードへの修正コメント、承認後の動画生成、追加修正に対応するとREADMEに記載されています。テーマ、パーツ、エフェクト、トランジション、サウンド、テンプレート、スキルもリポジトリに含まれます。

## 目的・背景

- 動画制作をAIエージェントとの対話で進め、プレビュー確認や変更指示をWebアプリで行うための一式を提供します。READMEはローカルコンピューターで動作し、動画や設定を`.data/`に保持すると説明しています。

## 依存関係

- README記載の必須ツールはNode.js 22以上、最近のFFmpeg、最近のuvです。yt-dlpは公開リンクの参照動画ダウンロード用の任意ツールで、なくてもセットアップを続行すると説明されています。

## 実行条件

- Claude Code、ChatGPT desktop、ChatGPT Codex、Cursor、Gemini CLI、GitHub Copilotを公式サポート対象として記載。READMEは他のAIエージェントでも動作するとしています。通常セットアップは約2.5 GB、Liteは約1 GBと記載され、Liteではギャラリー・例動画や自分のクリップ／録音音声を使う編集ツールなどが省かれます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AIエージェントに`setup https://github.com/blotato/contentskills`と伝えてセットアップします。Lite構成は`setup lite https://github.com/blotato/contentskills`。エージェントなしの場合は、リポジトリのフォルダー内で`npm run setup`、続けて`npm start`を実行するとREADMEに記載されています。動画作成・編集はエージェントに依頼し、届いたリンクでプレビューと修正を行い、**Approve and make the video**を押して生成します。

## 変更履歴

- 2026-12-24: 初回登録

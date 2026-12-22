---
name: "open-yoki"
genre: "agent-framework"
url: "https://github.com/jacke-pp/open-yoki"
repo: "jacke-pp/open-yoki"
license: "MIT"
stars: 1839
language: "JavaScript"
created: "2026-10-28"
updated: "2026-10-28"
forks: 60
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3905
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された配信機能、費用、動作条件は作者の説明であり、実機での動作や再現性は未確認。完全なサーバー構築手順として案内されているSETUP.mdは添付されていないため、その内容も未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2122611952098984344"]
fetched_at: "2026-12-22T17:43:48.963025+00:00"
---

# open-yoki

## 出来ること

- 作者のREADMEによると、Node.js製のAIライブ配信システム。無頭Chromeで16:9の配信画面を描画し、ffmpegでRTMP配信する。チャット応答、音声、デジタルアバター、価格表示、自動配信スケジュールなどを備えると説明されている。Binance Square以外にもRTMP受信先へ配信できるとのこと。各機能の実動作は未確認。

## 目的・背景

- READMEでは、作者が運用するAI配信者「yoki」の2026年10月24日時点のコード（v150）を基に、本人の外見・声・人格・アカウントおよび金銭関連機能を除いて公開したものと説明。元の配信者の素材やアカウントは含まれず、利用者が独自の配信者を設定する想定。

## 依存関係

- README記載の主な構成・外部サービスはNode.js、ffmpeg、Vidu、火山引擎RTC・豆包音声、OpenRouterまたはDeepSeek。心機能にはClaude Code CLIまたはDeepSeekが選択肢として記載されている。各サービスの料金や利用条件はREADMEの説明であり、現行条件は未確認。

## 実行条件

- ローカル試行にはNode.js 22以上とffmpegが必要とREADMEに記載。サーバーはx86_64 Ubuntu、推奨4コア・8GB RAM。キーなしでは脳と音声が無効で、静止画による読み込み確認に限られるとの説明。必要なAPIキー、モデルやサービスごとの条件は構成により異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のローカル起動例：`cd app && npm install && npm test`、続けて `IDOL=example AVATAR=mock MODE=test node server/index.mjs`。独自配信者は `app/idols/example` を複製し、`config.mjs` のID、`profile.mjs`、`PLACES`を設定し、画像を `app/public/art/<id>/looks/s1.jpg` に置いて、設定ファイルに `IDOL=<id>` を指定する。サーバー全体の手順は `SETUP.md` を参照するよう案内されているが、そのファイルは今回の資料に含まれず内容未確認。

## 変更履歴

- 2026-12-22: 初回登録

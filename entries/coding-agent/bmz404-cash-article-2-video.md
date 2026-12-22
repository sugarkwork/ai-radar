---
name: "Cash-Article-2-Video"
genre: "coding-agent"
url: "https://github.com/bmz404/Cash-Article-2-Video"
repo: "bmz404/Cash-Article-2-Video"
license: "MIT"
stars: 89
language: "JavaScript"
created: "2026-12-18"
updated: "2026-12-18"
forks: 24
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 4715
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の試作必須という説明に対し、READMEでは全編を直接選択できる。 元投稿では試作動画の承認が必須とされるが、READMEでは全編の直接生成も選択可能。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134837375062991152"]
fetched_at: "2026-12-21T07:26:10.907029+00:00"
---

# Cash-Article-2-Video

## 出来ること

- Xの記事、スレッド、草稿からナレーション付き教程動画を制作する。既定は1920×1080、60fps。15秒・20秒の試作を選択でき、試作時はフィードバックを待つ。Final.mp4、Video.mp4、Voice.wavと、選択に応じて効果音・音楽の分離トラックを出力する。

## 目的・背景

- 記事から一つの講義テーマを選び、台本、音声、配色を決めてから動画を編集する。試作を使って全編制作前に確認できる。

## 依存関係

- ローカルレンダリングにはPython 3.10以上、FFmpegとffprobe、Chromium、Inter、Noto Sans CJK SCを使用する。音声合成は任意でElevenLabsの認証情報が必要。ReelCueは別途導入する。

## 実行条件

- Codexの既定のスキル配置先にクローンし、新しいセッションで開始する。録音を使う場合はタイムコード付き字幕か文字起こしツールを用意する。外部サービスは課金される場合がある。

対応言語: READMEではエージェントが会話の言語に従い、ナレーション言語は別途指定できると説明。個別言語の保証は不明。（出典: https://github.com/bmz404/Cash-Article-2-Video）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/bmz404/Cash-Article-2-Video.git ~/.agents/skills/cash-article-to-video` を実行する。
2. 新しいセッションで記事を貼り、`$cash-article-to-video` を指定してテーマ候補を依頼する。
3. テーマ、台本、音声、配色を選ぶ。
4. 必要なら15秒または20秒の試作を選び、承認後に全編を生成する。

## 変更履歴

- 2026-12-22: 初回登録

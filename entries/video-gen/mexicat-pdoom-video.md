---
name: "I'm Upping My P(doom) — music video"
genre: "video-gen"
url: "https://github.com/mexicat/pdoom-video"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は703本のプロンプトを集めたリポジトリと説明しているが、対象READMEは単一のコード描画ミュージックビデオの制作・レンダリングプロジェクトを説明している。投稿のプロンプト本数やSkillryでの再現に関する説明はREADMEでは確認できない。 投稿は703本のプロンプト集、Skillry上の418本の再現、他のプロンプト数などを述べているが、添付READMEは単一のミュージックビデオ制作プロジェクトを説明しており、これらの主張を裏付けていない。README記載の機能や性能は作者の説明で、独立検証はしていない。"
repo: "mexicat/pdoom-video"
stars: 4237
forks: 463
open_issues: 2
size_kb: 16306
language: "TypeScript"
created: "2026-09-24"
updated: "2026-10-05"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tetumemo/status/2132241715453186354"]
fetched_at: "2026-12-26T22:48:06.548546+00:00"
---

# I'm Upping My P(doom) — music video

## 出来ること

- TypeScriptとthree.jsによるコード描画のミュージックビデオをブラウザーでプレビューし、headless Chromeとffmpegを使って動画として書き出せる。READMEは、歌詞の単語タイミングに同期したカラオケ文字表示を挙げている。

## 目的・背景

- READMEによると、コンセプト、歌詞のタイミング調整、音声分析、レンダラー、各シーン、レンダリングをClaude（Opus 5.5）との会話で制作したプロジェクト。

## 依存関係

- レンダラーにはbun、Google Chrome、libx264付きffmpegが必要。タイミングデータの再生成にはuvも必要で、README記載の分析パイプラインではDemucsやWhisperなどを使用する。

## 実行条件

- プレビューはappディレクトリでbun install後にbunx viteを実行する。書き出し例はbun scripts/render.ts video --samples auto --shutter 0.2 --out ../out/pdoom.mp4。README記載の標準出力は1920×1080、60 fps。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. bun、Google Chrome、libx264付きffmpegを用意する。2. appディレクトリでbun installを実行する。3. bunx viteでプレビューする。またはREADME記載のrender.tsコマンドで動画を書き出す。

## 変更履歴

- 2026-12-26: 初回登録

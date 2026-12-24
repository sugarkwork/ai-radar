---
name: "YouTube Clipper Skill"
genre: "coding-agent"
url: "https://github.com/op7418/Youtube-clipper-skill"
repo: "op7418/Youtube-clipper-skill"
license: "MIT"
stars: 2459
language: "Python"
created: "2026-01-22"
updated: "2026-01-22"
forks: 345
open_issues: 13
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 56
archived: false
flags: ["unverified"]
risk_notes: "READMEにある字幕翻訳の「API呼び出し95%削減」「10倍高速」などの数値は作者側の記載で、独立した検証結果は確認できていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2135933492059930896"]
fetched_at: "2026-12-24T14:59:00.948836+00:00"
---

# YouTube Clipper Skill

## 出来ること

- YouTube動画から字幕を取得し、Claudeによる内容分析で話題ごとの章を作成して、選んだ区間を切り出す。字幕の中英翻訳、動画への字幕焼き込み、章ごとの要約生成にも対応するとREADMEに記載されている。

## 目的・背景

- 長い動画から話題ごとの区間を見つけ、短いクリップとして切り出す作業を支援するClaude Code用スキル。固定時間での分割ではなく、字幕内容に基づく章分けをうたっている。章分けや翻訳の品質は独立確認されていない。

## 依存関係

- README記載の依存関係はPython 3.8以上、yt-dlp、FFmpeg（字幕焼き込みにはlibass対応）、およびPythonパッケージのpysrtとpython-dotenv。インストール手順は依存パッケージの導入とFFmpeg等の確認を行う。

## 実行条件

- Claude Code上で利用する。READMEの例ではYouTube URLを指定して依頼する。動画のダウンロードと英語字幕の取得後、Claudeが字幕を分析し、利用者が章を選択してクリップ処理を行う。処理結果は既定で作業ディレクトリ内のyoutube-clipsに出力される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推奨導入方法は `npx skills add https://github.com/op7418/Youtube-clipper-skill`。導入後、Claude Codeに `Clip this YouTube video: https://youtube.com/watch?v=VIDEO_ID` のように依頼する。実行にはREADME記載のPython、yt-dlp、FFmpeg等の要件を満たす必要がある。

## 変更履歴

- 2026-12-24: 初回登録

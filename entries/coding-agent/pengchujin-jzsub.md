---
name: "JZSub"
genre: "coding-agent"
url: "https://github.com/pengchujin/jzsub"
repo: "pengchujin/jzsub"
license: "MIT"
stars: 1060
language: "Python"
created: "2026-07-10"
updated: "2026-07-29"
forks: 106
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 829
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cryptowluha/status/2132179698633568379"]
fetched_at: "2026-12-27T02:29:00.799731+00:00"
---

# JZSub

## 出来ること

- READMEでは、動画URLから動画・封面・字幕を取得し、字幕を翻訳してSRT/ASSまたは字幕焼き込み済みMP4を作るCodexスキルとして説明されている。`--deliver`で`full`、`video`、`subs`、`bilingual-subs`を選べる。プラットフォームで利用できる形式や字幕、ログイン要件は異なるとREADMEに記載されている。

## 目的・背景

- Codexから動画URLを渡し、動画取得から翻訳、字幕描画、焼き込み、成果物の確認・交付までをまとめて進める用途として案内されている。

## 依存関係

- README記載の依存関係はPython 3.10以降、yt-dlp、Deno 2.3以降、libass対応のFFmpeg/ffprobe、MiSans Bold。MiSansのフォントファイルはリポジトリに含まれず、READMEは小米HyperOS公式ページからの取得を案内している。

## 実行条件

- READMEではNode.js 18以降を`npx skills add`によるインストールに必要としている。手動導入はリポジトリの`skills/jzsub`を`~/.codex/skills`へコピーする手順。対象プラットフォームごとの利用可能形式・字幕・ログイン要件は異なる。

対応言語: READMEは字幕翻訳の既定の出力言語を中国語とし、`--target-lang`で日本語、フランス語などを指定できると説明している。これは翻訳先言語についての記述。（出典: https://github.com/pengchujin/jzsub）
日本語対応: 字幕翻訳の出力先として日本語を指定できるとREADMEに記載。入力字幕言語の対応範囲はこの記述だけでは確認できない。（出典: https://github.com/pengchujin/jzsub）

## 最短手順

- README記載のCodex向け導入・実行例：

```bash
npx skills add pengchujin/jzsub --skill jzsub -g -a codex -y
```

Codexの新しいタスクで次の形式を送る：

```text
$jzsub https://www.youtube.com/watch?v=VIDEO_ID
```

交付内容を絞る場合はスクリプトに`--deliver video`、`subs`、`bilingual-subs`などを指定できる。

## 変更履歴

- 2026-12-27: 初回登録

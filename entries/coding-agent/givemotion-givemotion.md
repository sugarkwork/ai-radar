---
name: "givemotion"
genre: "coding-agent"
url: "https://github.com/givemotion/givemotion"
repo: "givemotion/givemotion"
license: "MIT"
stars: 104
language: "JavaScript"
created: "2026-10-27"
updated: "2026-11-27"
forks: 12
open_issues: 1
commits_30d: 76
commit_cadence: "daily"
commits_90d: 100
size_kb: 70767
archived: false
flags: ["unverified"]
risk_notes: "README記載の再現性、部分再レンダリングの速度・同一性、チェック機能の有効性、各エージェントでの互換性は独立検証していない。対応する自然言語はREADMEから確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120077753437601931"]
fetched_at: "2026-11-28T02:14:00.087256+00:00"
---

# givemotion

## 出来ること

- READMEによると、givemotionはAIコーディングエージェントがHTML/CSS/JavaScriptで動画を作り、チェック・フレーム確認・修正を経てMP4などにレンダリングするエンジン。ローンチ動画、解説動画、アニメーションチャート、縦型ショート、UIデモ、タイトル映像などを例示している。READMEは、再レンダリングの再現性や変更箇所だけを再描画する仕組みも説明しているが、これらの性能・効果は独立検証していない。実写風の映像素材そのものを生成する機能はないと説明している。

## 目的・背景

- 作者は、動画モデルで一部を直す際に映像全体が再生成され他の部分も変わる課題に対し、コードによる編集で指定した変更を反映するエンジンを作ったと説明している。MITライセンスで公開し、利用・フォーク・製品化できるとしている。

## 依存関係

- README記載の必要条件はNode.js 20以上とffmpeg。Chromeは端末上のものを検出するか、`npx givemotion install`でダウンロードするとしている。AIエージェントの利用にはClaude Code、Codex、Cursorなどを例示。

## 実行条件

- 初期化にはプロジェクトフォルダで `npx givemotion init my-video` を実行する。既存プロジェクトには `npx givemotion skill` でエージェント向け指示を追加できる。環境確認には `npx givemotion doctor`、開発中の動画確認には `npx givemotion dev my-video` を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上とffmpegを用意し、プロジェクトフォルダで `npx givemotion init my-video` を実行する。続けてエージェントに作成したい動画を自然文で指示し、チェック・フレーム確認・修正を経て `out/video.mp4` をレンダリングする。

## 変更履歴

- 2026-12-04: 初回登録

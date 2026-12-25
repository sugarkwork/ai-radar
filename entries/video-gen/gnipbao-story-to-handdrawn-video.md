---
name: "story-to-handdrawn-video"
genre: "video-gen"
url: "https://github.com/gnipbao/story-to-handdrawn-video"
repo: "gnipbao/story-to-handdrawn-video"
license: "MIT"
stars: 2644
language: "HTML"
created: "2026-07-21"
updated: "2026-09-22"
forks: 361
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 643548
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順を出典とした登録。実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2123681413853540408"]
fetched_at: "2026-12-25T14:16:33.850054+00:00"
---

# story-to-handdrawn-video

## 出来ること

- 中文故事または順序付き画像から、3:4縦型・無音の手描き風アニメーションを作成する。Agent Skillが分镜や生图ツールの呼び出しを担い、ローカルのスクリプトが素材を処理し、Remotionでレンダリングする。アニメーションは文字・白黒画稿・カラー画像を順に表示する方式と、ページ全体を右下からめくる方式を選べる。既存の绘本画像をページめくり動画にする使い方も記載されている。

## 目的・背景

- 故事文本や手元の画像を、後からナレーションを加えられる手描き風動画にするプロジェクト。READMEでは、画风や配色の選択、参考画像をもとにした新しい画风の作成・ローカル保存、同じ場面を使ったスタイル比較用の图库も説明している。

## 依存関係

- README記載の環境はNode.js 20以上、Python 3.10以上、FFmpeg（ffprobeを含む）、npm、およびChromeまたはRemotion対応ブラウザー。新しい画像の生成にはAgentから呼び出せる画像生成ツールが必要。READMEは「ローカルツール」がモデルのオフライン実行を意味しないと説明している。

## 実行条件

- レンダラーを`git clone`し、`npm ci`を実行してから、利用するAgentに対応したskillsディレクトリへ`skill-package/story-to-handdrawn-video`をコピーする手順が示されている。Agent外から呼び出す場合は`STORY_VIDEO_PROJECT`にプロジェクトの絶対パスを設定する。CLIでは計画、素材生成タスク準備、インポート、プレビュー、レンダリングを段階的に実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、リポジトリをcloneして`npm ci`を実行し、SkillをCodex、Claude Code、Kimi Codeなどの対応ディレクトリへコピーする。Agentで`使用 $story-to-handdrawn-video`と故事を入力すると、分镜・角色参考・ページ画像の生成、文字確認、素材取り込み、レンダリングを進める。まずプレビューを作成し、確認後に正式出力する。生成画像の作成にはAgentが呼び出せる生图ツールが必要。

## 変更履歴

- 2026-12-25: 初回登録

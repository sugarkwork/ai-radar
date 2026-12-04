---
name: "OpenMotion"
genre: "video-gen"
url: "https://github.com/nexu-io/openmotion"
repo: "nexu-io/openmotion"
license: "Apache-2.0"
stars: 17236
language: "TypeScript"
created: "2026-05-11"
updated: "2026-11-28"
forks: 1725
open_issues: 139
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 913239
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/naka_1717/status/2126643289361436857"]
fetched_at: "2026-11-29T00:36:57.163646+00:00"
---

# OpenMotion

## 出来ること

- READMEによると、参照動画やソーシャル動画リンクをもとに、ショットやトランジションを再構成し、ブランド素材やコピーを使った動画を制作できます。画像・動画・音楽・音声を扱い、Studioでタイミングを編集し、同じプロジェクトからMP4をレンダリングできます。HyperFrames形式のプロジェクトZIPを読み込み、対応するプロジェクト構成なら編集を続けられます。

## 目的・背景

- READMEは、Claude MotionやCapCutのオープンソース代替として紹介しています。また、ショット順、タイミング、トランジションを記述・共有するMarkdown形式「Motion.md」を導入しています。

## 依存関係

- ローカル実行手順ではGit、npm、Node.js 26.11.1を指定し、依存関係の導入に `npm ci` を使います。エージェント経由のクラウド接続は、READMEによるとホストされたStreamable HTTP MCPエンドポイントとOAuth 2.1を利用します。

## 実行条件

- ローカルではリポジトリを取得し、`npm ci`、`npm run build:studio`、`npm start` の順に実行します。起動時に表示されるstudioUrlまたはpreviewUrlを開きます。エージェント接続ではSkillのインストールだけではMCP接続は完了せず、別途接続設定とOAuth認証が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のローカル手順は、`git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false clone --depth 1 --single-branch --branch main https://github.com/nexu-io/openmotion.git`、`cd openmotion`、`npm ci`、`npm run build:studio`、`npm start` の順です。起動後、表示されたstudioUrlまたはpreviewUrlを開き、Template libraryを選びます。

## 変更履歴

- 2026-12-04: 初回登録

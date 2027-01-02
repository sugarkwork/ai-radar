---
name: "OpenHeyGen"
genre: "video-gen"
url: "https://github.com/imagine-art/OpenHeyGen"
repo: "imagine-art/OpenHeyGen"
license: "Apache-2.0"
stars: 47
language: "TypeScript"
created: "2026-12-26"
updated: "2027-01-01"
forks: 34
open_issues: 79
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 58367
archived: false
flags: ["unverified"]
risk_notes: "投稿は「写真と音声」と説明していますが、READMEのQuick startではイラストのプレゼンターを選び音声を録音する手順が案内されています。写真を使う手順はREADME上で確認できる一方、投稿の説明どおりの入力組み合わせや結果は独立検証していません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/TheArthiAI/status/2137530648730771543"]
fetched_at: "2027-01-01T23:10:11.945386+00:00"
---

# OpenHeyGen

## 出来ること

- READMEによると、ブラウザーで台本と音声録音から字幕付きアバター動画を作成できます。写真のプレゼンター追加、字幕編集、動画書き出しにも対応すると説明されています。

## 目的・背景

- 台本やメディアをブラウザーのStudioで編集し、動画またはインタラクティブHTMLとして出力するプロジェクトです。プロジェクトはブラウザープロファイルに保存され、Exportで編集可能なコピーを移せるとREADMEに記載されています。

## 依存関係

- ソース実行にはNode.js 22.24とnpmが必要です。ローカルAIセットアップにはGitとPythonまたはuvが必要とREADMEに記載されています。

## 実行条件

- ブラウザー版はTalking Avatarを開き、イラストのプレゼンターを選んで音声を録音し、音声利用許可を確認してプレビュー・書き出しする手順です。ソースからは`npm ci`の後に`npm run dev`を実行します。ローカルGPUモデルはComfyUIを導入し、画像用約12.2 GBまたは動画用約4.4 GBに加えてエンジンのダウンロードが必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーで[Talking Avatar](https://imagine-art.github.io/OpenHeyGen/#/tool/talking-avatar)を開き、イラストのプレゼンターを選択して音声を録音します。利用許可を確認し、プレビューして書き出します。ソース実行はNode.js 22.24とnpmを用意し、`git clone https://github.com/imagine-art/OpenHeyGen.git`、`cd OpenHeyGen && npm ci`、`npm run dev`の順に実行します。

## 変更履歴

- 2027-01-02: 初回登録

---
name: "Video Explainer"
genre: "coding-agent"
url: "https://github.com/petergyang/video-explainer"
repo: "petergyang/video-explainer"
license: "MIT"
stars: 833
language: "Python"
created: "2026-11-15"
updated: "2026-11-25"
forks: 98
open_issues: 1
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 1067
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/RealMarvelX/status/2130922933086228634"]
fetched_at: "2026-12-10T09:23:51.452399+00:00"
---

# Video Explainer

## 出来ること

- 公式READMEによると、トピック、文書、コードベース、URLから短い解説動画を作成するエージェントスキル。Motion（2Dキネティックグラフィックス）、Illustrated（手描き風イラスト）、3D（Three.jsのカメラ移動）の3スタイルがあり、字幕、Webメディアや引用、任意のナレーション、音楽・効果音を追加できると説明されている。これらはREADME上の機能説明であり、独立した実動作確認ではない。

## 目的・背景

- 作者は、AIが既定では静的なスライド形式の解説動画を作りがちだとして、動きのあるビジュアルを使った動画を作成するスキルとして紹介している。

## 依存関係

- README記載の必須要件はffmpeg、Python 3.10以降、Node.js 22以降。任意要件として、Web動画クリップ取得用のyt-dlp、カスタム3Dメッシュ用のBlender、Gemini TTSとLyria用のGemini APIキー（課金有効化）が挙げられている。READMEはディスク容量の目安を通常約400 MB、ローカル音声合成を有効にする場合約1.4 GBとしている。

## 実行条件

- READMEによると、インストールは対応エージェントに提示するプロンプト、または `npx skills add petergyang/video-explainer --skill video-explainer --global --yes` で行う。初回実行時に必要なソフトウェアを確認し、不足分のインストールを提案するとされる。Gemini APIを利用する場合はキーを `~/.config/video-explainer/.env` に `GEMINI_API_KEY` として設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) 対応エージェントに `Install the /video-explainer skill globally from https://github.com/petergyang/video-explainer` を提示するか、npxでインストールする。2) `/video-explainer explain how black holes form` のように題材を指定する。3) Motion、Illustrated、3Dのスタイルと字幕の有無を選び、必要なら説明の深さ、長さ、無音、縦長9:16を指定する。4) 生成された下書きをブラウザーのレビュー画面で確認し、フィードバックして反復する。実行結果は独立検証していない。

## 変更履歴

- 2026-12-10: 初回登録

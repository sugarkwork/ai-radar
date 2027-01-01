---
name: "mini-game-video-skill"
genre: "video-gen"
url: "https://github.com/springwall/mini-game-video-skill"
repo: "springwall/mini-game-video-skill"
license: "MIT"
stars: 139
language: "unknown"
created: "2026-12-10"
updated: "2026-12-13"
forks: 2
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 440
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137873947651616770"]
fetched_at: "2027-01-01T08:46:26.601224+00:00"
---

# mini-game-video-skill

## 出来ること

- READMEでは、無頭ブラウザーで手元の小游戏を実際に操作して録画し、フック、タイトル、玩法、システム、高光、実際の結算画面を含む宣伝動画に編集すると説明しています。画面構成は縦版・横版に対応し、解説とBGMを-14 LUFSでミックス、納品前に解説音声が成片に含まれることを確認する手順です。

## 目的・背景

- 小游戏の実際のプレイ映像を使った宣伝動画を制作するための Agent Skill です。READMEは、AIによる画面生成、コードからの画面描き直し、スクリーンショット連結を使わず、実際の操作と録画を行う方針を示しています。

## 依存関係

- 録画にはChromeまたはChromium、確認にはffmpegとffprobeが必要です。解説を推奨の方法で生成する場合はTTS APIを利用し、BGMはローカルで合成するとREADMEにあります。

## 実行条件

- 再生可能なHTMLファイル、ゲーム一式、またはプレイ可能なリンクを用意します。素材が揃い、ローカルで開け、ログイン・支払い・プラットフォーム審査なしで主画面に入れることが前提です。ブラウザーとffmpeg/ffprobeは事前にインストールしておく必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- SkillをClaude Code、Codex、Muse、Google AntigravityのREADME記載先へ配置し、ゲームファイルを渡して「ゲーム名の70秒、16:9動画を制作」と依頼します。未指定の条件があれば先に質問し、録画前にゲームが起動・操作できるかと結算画面まで確認します。完全に遊べない場合は録画や画面の捏造をせず停止し、問題と必要な素材を伝えます。

## 変更履歴

- 2027-01-01: 初回登録

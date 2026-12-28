---
name: "koubou-video-edit"
genre: "video-gen"
url: "https://github.com/lishanglong90/koubou-video-edit"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEによると、Ubuntu 24.04 x86_64以外では未検証です。また、サムネイル用ISNet重みの個別ライセンスは明記されておらず、商用利用可否は不明とされています。作者が報告したテスト結果は独立実測ではありません。"
repo: "lishanglong90/koubou-video-edit"
stars: 215
forks: 43
open_issues: 0
size_kb: 221
language: "Python"
created: "2026-12-26"
updated: "2026-12-26"
archived: false
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/yttySs/status/2137202617789055135"]
fetched_at: "2026-12-28T06:51:57.482617+00:00"
---

# koubou-video-edit

## 出来ること

- 録画済みの一人語り動画を、文字起こし、無音区間の検出、指定区間の連結、字幕、画面合成、音楽、カバー画像の作成を経て縦型動画に編集するPythonスクリプトとClaude skill。READMEでは1080×1920出力、SRT字幕、横型出力、自動チェック機能も説明されています。これらはREADMEに記載された機能で、独立した動作確認はしていません。

## 目的・背景

- 作者は、自身が使う縦型口播動画のAI編集ワークフローをオープンソースのskillとしてまとめたと説明しています。READMEでは、中国語音声を主な対象とし、Claudeを使わずスクリプトを個別に実行する方法も案内しています。

## 依存関係

- README記載のシステム要件はPython 3.12〜3.14、libassとlibx264を含むffmpeg、git、curl、Noto Sans CJK SCのBoldおよびBlackフォントです。Python依存パッケージはrequirements.txtから導入し、setup.shがモデルと楽器録音をダウンロードするとしています。

## 実行条件

- READMEではUbuntu 24.04 x86_64でテストしたと記載し、Windowsは非対応、Apple MシリーズとARM Linuxは未テスト、Apple Intelはonnxruntimeの対応パッケージがないため導入できないとしています。音声認識は中国語向けで、英語だけの動画は未テストです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、README記載のシステム依存を導入します。続けて仮想環境を作成し、`pip install -r skills/koubou-video-edit/requirements.txt`、`bash skills/koubou-video-edit/scripts/setup.sh`を実行します。Claude Codeではskillフォルダを`~/.claude/skills`へコピーし、自己実行では`skills/koubou-video-edit/scripts/koubou.py`の`new`、`listen`、`cut`、`align`、`frames`、`still`、`sound`、`cover`、`render`、`check`を順に使う手順がREADMEにあります。

## 変更履歴

- 2026-12-28: 初回登録

---
name: "Vocaloid-Style MV Pipeline"
genre: "video-gen"
url: "https://github.com/EGSECDA/vocaloid-style-mv-pipeline"
repo: "EGSECDA/vocaloid-style-mv-pipeline"
license: "MIT"
stars: 374
language: "JavaScript"
created: "2026-10-04"
updated: "2026-11-04"
forks: 23
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 17991
archived: false
flags: ["unverified"]
risk_notes: "The README's showcase render time (about 4 minutes for a 1080p30 film on an RTX 3080) is the author's report; independent performance and usability verification are unavailable."
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2137916296771629307"]
fetched_at: "2026-12-31T20:06:32.695229+00:00"
---

# Vocaloid-Style MV Pipeline

## 出来ること

- READMEでは、楽曲と歌詞から歌詞付きMVを制作するためのClaude Code skillとプロジェクトテンプレートとして説明されています。Canvas2Dで各フレームを描画し、WebGL2で合成、Playwrightでキャプチャし、ffmpegでエンコードする構成です。シーンライブラリ、JIZURAの歌詞レイヤー、ビート解析・歌詞タイミング用ツール、画像生成ツール、Blender toon 3D用スクリプト、レビューと納品用ツールを含むと記載されています。

## 目的・背景

- ボカロ系の手書き風歌詞MVやモーショングラフィックスを、エージェントとコードベースのアニメーションエンジンで制作するためのキットです。READMEは、フレームが楽曲時刻tの関数として描画され、任意フレームの再レンダリングや並列処理ができる設計だと説明しています。

## 依存関係

- READMEに記載された構成要素は、Canvas2D、WebGL2、Playwright、ffmpeg、librosa、faster-whisper、JIZURA、Blenderです。完全な依存パッケージ一覧や各ツールの必須条件は、提示されたREADME本文では確認できません。

## 実行条件

- READMEには、環境確認手順として `python skills/vocaloid-style-mv/scripts/check_env.py` が掲載されています。レンダラーはヘッドレスブラウザーを使い、Blender toon 3DのショットスクリプトはBlender 5.x向けと記載されています。OSや全依存関係のバージョン条件は提示された本文からは確定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の最初の手順は、プロジェクト内で `python skills/vocaloid-style-mv/scripts/check_env.py` を実行してマシン環境を確認することです。続くQuick startの本文は提示資料に含まれていません。

## 変更履歴

- 2026-12-31: 初回登録

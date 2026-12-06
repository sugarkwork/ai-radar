---
name: "ReelCue"
genre: "coding-agent"
url: "https://github.com/bmz404/ReelCue"
repo: "bmz404/ReelCue"
license: "MIT"
stars: 115
language: "Python"
created: "2026-12-03"
updated: "2026-12-03"
forks: 19
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 204395
archived: false
flags: ["unverified"]
risk_notes: "投稿の「免版权」や「一键」について、READMEはサンプルごとに利用条件の確認が必要とし、ワンクリックでの完成を保証していない。例は以前の開発時のもので、現行リリースのテストではない。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/leaf_sanren/status/2129085860159299610"]
fetched_at: "2026-12-06T04:39:19.017062+00:00"
---

# ReelCue

## 出来ること

- AIアシスタントが音楽の参考動画と対象動画を別々に分析し、重要な出来事に印を付け、新しい編集に合わせた作曲スクリプトを作成する。楽曲、効果音、会話音声を含む出力や、楽曲のみの出力を作る構成がREADMEに記載されている。スクリプト単独では作曲しない。

## 目的・背景

- 参考動画から音楽のスタイルを参照し、対象動画の展開に合わせて音楽の盛り上がりや変化、終わりを組み立てる設計。READMEでは、映像・長さ・フレームレートはデフォルトで維持すると説明している。

## 依存関係

- Python 3.10以上とFFmpegが必要。`requirements.txt`の依存関係を導入する。録音フレーズのテンポや音程を変更するにはrubberbandフィルターを含むFFmpegビルドが必要。Demucsによる音源分離とfaster-whisperによる発話タイミング取得は任意で、別途導入とモデル重みの取得が必要になる場合がある。

## 実行条件

- 必要なファイルを読める、動画フレームを確認できる、Pythonを書いて実行できる、FFmpegを呼び出せるAIアシスタントを使う。各クライアントはすべてテスト済みではない。参考動画は適法にアクセスできるリンクか、使用許可のあるローカルコピーを用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 配布物を展開し、`reelcue`フォルダー全体をプロジェクトのルートに置く。既存の同名フォルダーがあればバックアップする。2. Python 3.10以上とFFmpegを用意し、仮想環境を有効にして`reelcue`ディレクトリから`python -m pip install -r requirements.txt`を実行する。`ffmpeg -version`、`ffprobe -version`、`python scripts/cue.py --help`で確認する。3. 対応するアシスタントでプロジェクトを開き、「Read `reelcue/SKILL.md` in this project and use ReelCue to score my video.」と依頼する。参考動画と対象動画の両方がある場合は添付し、どちらが参考でどちらが対象かを伝える。

## 変更履歴

- 2026-12-06: 初回登録

---
name: "film-director"
genre: "coding-agent"
url: "https://github.com/nocodehack/film-director"
flags: ["unverified"]
risk_notes: "READMEではWindows 11でのみテストしたと記載されている。Mac/LinuxやClaude Code以外のエージェントでの動作は未確認。約37分での生成などの制作結果は作者の報告で、独立検証されていない。"
repo: "nocodehack/film-director"
stars: 31
forks: 7
open_issues: 0
size_kb: 3090
language: "GLSL"
created: "2026-12-22"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2136280782989566205"]
fetched_at: "2026-12-25T13:35:38.820961+00:00"
---

# film-director

## 出来ること

- Claude Codeで、アイデアと音声からコード描画の3D映画を制作するためのスキル。READMEでは脚本・音声、絵コンテ、キャラクター、照明、動き、カメラ、音の7工程を案内し、スターター作品と制作・検査用スクリプトを収録すると説明している。Blenderやダウンロードする3Dモデルは使わず、Chromeで各フレームを描画する構成。

## 目的・背景

- 作者は、各工程で次へ進む前に確認を入れ、絵コンテや動き、照明、カメラの問題を早い段階で見つける制作フローとして説明している。READMEにある生成時間や作例は作者による報告。

## 依存関係

- Claude Code、Python 3.10以降、Google Chrome、FFmpegが必要。READMEの手動導入手順ではPlaywright、Pillow、NumPyをpipでインストールする。音声には自分で録音した音声、または自分のElevenLabsキーを使う方法が記載されている。

## 実行条件

- READMEの手動導入手順はWindows (PowerShell)、Mac、Linux向け。作者がテストした環境はWindows 11のみ。グラフィックカードは最終レンダリングに有用と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude CodeにREADME記載のインストール指示を貼り付けてスキルを導入し、新しい空フォルダーでClaude Codeを開いて `/film-director` と短い映画のアイデアを入力する。手動導入ではリポジトリをClaude Codeのskillsフォルダーへcloneし、`python -m pip install playwright pillow numpy`（Mac/Linuxでは`python3`）を実行する。

## 変更履歴

- 2026-12-25: 初回登録

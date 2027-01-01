---
name: "claude-2D-animation"
genre: "video-gen"
url: "https://github.com/sanskarprajapati/claude-2D-animation"
repo: "sanskarprajapati/claude-2D-animation"
license: "MIT"
stars: 320
language: "Python"
created: "2026-12-26"
updated: "2027-01-01"
forks: 44
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 84477
archived: false
flags: ["unverified"]
risk_notes: "READMEの評価点や品質・弱点の記述は作者側の報告で、独立した評価ではない。画像サービスの料金や利用条件は利用するサービスに依存する。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138518011304960059"]
fetched_at: "2027-01-01T21:33:56.909303+00:00"
---

# claude-2D-animation

## 出来ること

- Claudeや他のコーディングエージェント向けのスキルで、短い2Dアニメ動画をstorytime、nightfall、chronicleの3スタイルで制作する。storytimeは音声とリップシンクのあるコミカルな動画、nightfallは台詞のない暗めの絵画調映像、chronicleはナレーション付きの歴史コメディを想定している。READMEでは、画像ツールで作画し、エージェントがアニメーション用コードを作成すると説明している。

## 目的・背景

- アイデアから短い2Dアニメを制作するワークフローと、描画・動き・演出のガイドやコードを提供する。READMEにあるサンプル評価や制作上の弱点は作者の報告であり、独立評価として確認されたものではない。

## 依存関係

- Python 3.10以上、ffmpeg、リポジトリ内のrequirements.txtに記載されたPythonパッケージが必要。作画には参照画像を受け付ける画像ツールを使える。音声はローカル音声のKokoroまたは任意のWAVファイルに対応するとREADMEに記載。画像サービスの利用料はサービスにより異なる。

## 実行条件

- Claude Codeではプラグインマーケットプレイスから追加してスキルをインストールするか、スキルフォルダを`~/.claude/skills`へコピーする。別のコーディングエージェントでは`skills/2d-animation/SKILL.md`を読ませる方法がREADMEに示されている。ローカル実行例はリポジトリをcloneし、仮想環境を作成してrequirements.txtをインストールする手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude Codeで`/plugin marketplace add sanskarprajapati/claude-2D-animation`、続けて`/plugin install 2d-animation@2d-animation`を実行する。2. `/storytime`、`/nightfall`、`/chronicle`のいずれかに題材を付けて依頼する。3. README記載のローカル例を使う場合はPython 3.10以上とffmpegを用意し、requirements.txtをインストールしてからサンプルの`shot.py`を実行する。

## 変更履歴

- 2027-01-01: 初回登録

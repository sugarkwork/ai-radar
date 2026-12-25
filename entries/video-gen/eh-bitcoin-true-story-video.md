---
name: "True Story Video"
genre: "video-gen"
url: "https://github.com/EH-bitcoin/true-story-video"
repo: "EH-bitcoin/true-story-video"
stars: 200
forks: 13
open_issues: 0
size_kb: 206251
language: "Python"
created: "2026-12-08"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2133525330707046693"]
fetched_at: "2026-12-25T06:45:45.139304+00:00"
---

# True Story Video

## 出来ること

- 一次資料を基にAIエージェントで短編ドキュメンタリーを制作するスキル。冒頭の問い、視聴者が確認できる細部、書き出した映像の検査方法を扱う。標準出力はMP4と編集用ZIP。MotionHarness Proの編集可能なプロジェクトも追加依頼できる。

## 目的・背景

- 史料や観測記録に基づき、映像で確認できる細部を中心に短編を構成する。READMEには完成例としてヴァイキングの木材、DARTの最終通信、デスバレーの動く岩を扱った作品が掲載されている。

## 依存関係

- 導入例はAgent Skills CLIを使用。手動導入ではSKILL.md、references、assets、scripts、agentsを同じスキルフォルダーに配置する。ローカル検査にはPython 3.8以上とFFmpegを使用する。

## 実行条件

- エージェントが読み込めるスキルディレクトリに配置する。手動導入やファイルベースのチャットへの添付にも対応するとのREADME記載がある。映像を生成できず文章のみを扱うエージェントでは、時刻付きの引き継ぎ資料を作成できる。元のコード・指示・編集用グラフィックはMIT。作品ごとの第三者素材の利用条件は各SOURCE.mdを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用したいディレクトリで `npx skills add EH-bitcoin/true-story-video --skill true-story-video` を実行する。エージェントに一次資料と映像の問いを渡し、MP4と編集用ZIPを依頼する。クローンしたリポジトリ内では `python skills/true-story-video/scripts/review_cut.py examples/logbook/film.mp4 --contract examples/logbook/cut.json --srt examples/logbook/en.srt` で同梱例を検査する。READMEによれば例の出力は288フレーム、12秒、英語字幕4キューのJSONレポートとなる。

## 変更履歴

- 2026-12-25: 初回登録

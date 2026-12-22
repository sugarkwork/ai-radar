---
name: "code-history-short"
genre: "video-gen"
url: "https://github.com/newbeeyu/code-history-short"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。READMEではedge-ttsの商用許諾が不明確とされ、商用時は許諾が明確な音声への変更を推奨している。incompetechの楽曲はCC BYに従う署名が必要と記載。"
repo: "newbeeyu/code-history-short"
stars: 21
forks: 1
open_issues: 0
size_kb: 5478
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134876690719633572"]
fetched_at: "2026-12-21T07:21:56.947529+00:00"
---

# code-history-short

## 出来ること

- PythonとSVGを使い、画像・動画生成モデルを使わずに縦型歴史アニメを制作するClaude Code用Skill。作者によると、参考動画の分析、脚本、音声の単語単位の時刻取得、絵コンテ、字幕・カメラ移動の同期に対応する。15〜20秒の冒頭を確認してから全編を制作する。

## 目的・背景

- 60〜90秒の歴史短編をコードで描画・編集するための制作手順。READMEは8段階の工程、10件の失敗例と回避策、76秒の『エミュー戦争』と20秒の『豚戦争』の制作例を紹介している。

## 依存関係

- Claude Code、Python、numpy、Pillow、resvg_py、edge-tts、FFmpeg。参考動画の取得用としてyt-dlpも掲載されている。

## 実行条件

- Claude Codeのskillsディレクトリに配置する。READMEにはPythonのバージョンや対応OSの明示なし。作者はClaude Code以外のツールを無料と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順。
```bash
git clone https://github.com/newbeeyu/code-history-short.git
cp -r code-history-short/code-history-short ~/.claude/skills/
pip install numpy pillow resvg_py edge-tts
cd ~/.claude/skills/code-history-short/scripts
python voice.py
python draw.py
python render.py
```
別途FFmpegをインストールする。作者によると出力先はout/demo.mp4。

## 変更履歴

- 2026-12-22: 初回登録

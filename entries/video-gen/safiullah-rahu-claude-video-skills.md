---
name: "Claude Video Skills"
genre: "video-gen"
url: "https://github.com/Safiullah-Rahu/claude-video-skills"
flags: ["unverified"]
risk_notes: "動画の品質やQAの検出精度は作者の説明に基づく。独立した性能評価は資料から確認できない。"
repo: "Safiullah-Rahu/claude-video-skills"
stars: 8
forks: 1
open_issues: 0
size_kb: 165162
language: "JavaScript"
created: "2026-10-27"
updated: "2026-11-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/safiullah_rahu/status/2120856815324033327"]
fetched_at: "2026-12-20T23:52:57.962309+00:00"
---

# Claude Video Skills

## 出来ること

- Claude Code向けに61の動画制作スキルを収録。作者によると、解説動画や縦型リールをHTML、SVG、three.jsで制作し、音声、音楽、QAレポートを生成できる。

## 目的・背景

- 動画形式ごとの構成、配色、編集テンポ、音響のルールをスキルとしてまとめ、Claude Codeから再利用するためのリポジトリ。

## 依存関係

- Claude Code、Node.js 18以上（HyperFrames系は22）、Python 3.10以上、EdgeまたはChrome、ffmpeg。READMEの導入例ではGSAP、playwright-core、ffmpeg-static、Kokoro、soundfile、scipy、numpy、Pillow、misaki[en]を使用する。

## 実行条件

- ローカルレンダリングを想定。各スタイルスキルに共有のexplainer-engineが必要。HyperFrames系はhyperframes@0.8.210を使用する。OS全般の動作保証範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、skills配下を~/.claude/skills/へコピーする。Windowsではユーザープロファイル内の.claude\skillsへコピーする。
2. explainer-engine/engineでnpm installを実行する。
3. python fonts/get_fonts.pyでフォントを取得する。中国語用には--cjkを付ける。
4. pip install kokoro soundfile scipy numpy pillow "misaki[en]"を実行し、EXPLAINER_PYにKokoroを導入したPythonのパスを設定する。
5. Claude Codeでexplainer-survival-scenarioなどのスキルを指定し、題材と出力指示を渡す。

## 変更履歴

- 2026-12-21: 初回登録

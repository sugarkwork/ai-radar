---
name: "Ricks Clips Style Kit"
genre: "video-gen"
url: "https://github.com/Nbill27/StyleRicksClipskit"
flags: ["unverified"]
risk_notes: "19本・約33,000フレームの分析は作者の報告。参考資料はスタイル研究用とされ、元動画の権利は各制作者に帰属する。素材の利用条件はTHIRD_PARTY_NOTICES.md等の確認が必要。GPU要件や各依存ソフトの対応バージョンはREADMEでは不明。"
repo: "Nbill27/StyleRicksClipskit"
stars: 35
forks: 9
open_issues: 0
size_kb: 23226
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 26
commits_90d: 26
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133396514353336376"]
fetched_at: "2026-12-25T07:30:56.878005+00:00"
---

# Ricks Clips Style Kit

## 出来ること

- 2DキャラクターをBlender製の3Dセットに配置し、連続したカメラ移動、ナレーション、単語単位の字幕、効果音を組み合わせた縦型動画を制作する構成。READMEではEEVEEによるGPUレンダリングとffmpegによる仕上げを説明している。

## 目的・背景

- Ricks Clipsの映像表現を参考に、自分の物語・脚本・キャラクター・ショットを制作するためのキット。作者は19本の動画をフレーム単位で分析したと報告している。

## 依存関係

- READMEの工程にはPython、Blender、EEVEE、three.js、HTML canvas、Whisper、ffmpegが登場する。PCレンダリング用にrender_pc.mjsとRENDER.batが用意されている。

## 実行条件

- READMEでは重い処理をPC上の.batファイルから実行し、EEVEEでGPUレンダリングすると説明している。開始時には脚本と承認済み音声ファイルを用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、python3 tools/new_project.py my-video で雛形を作成する。projects/my-video/script.txt と voice.mp3 を用意し、python3 tools/tighten_voice.py voice.mp3 voice_tight.wav を実行する。続いて python3 tools/timing.py voice_tight.wav projects/my-video/script.txt --out projects/my-video/work、python3 tools/captions.py projects/my-video/work/words.json projects/my-video/captions.ass、python3 tools/build_toon.py projects/my-video を順に実行する。その後は docs/04_PIPELINE.md を参照する。

## 変更履歴

- 2026-12-25: 初回登録

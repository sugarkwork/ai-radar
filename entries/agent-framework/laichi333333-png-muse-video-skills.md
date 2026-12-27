---
name: "Muse 视频制作技能集"
genre: "agent-framework"
url: "https://github.com/laichi333333-png/muse-video-skills"
repo: "laichi333333-png/muse-video-skills"
license: "unknown"
stars: 1
language: "TypeScript"
created: "2026-12-20"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 60818
archived: false
flags: ["unverified"]
risk_notes: "READMEは「全部纯免费路线」「不绑卡、不充值、不接付费 API」と説明する一方、個別技能について有料API等の選択肢を無効化・スキップすると記載している。利用条件は技能ごとに確認すること。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/zxcvbnm762981/status/2136953905829544238"]
fetched_at: "2026-12-26T23:58:17.382128+00:00"
---

# Muse 视频制作技能集

## 出来ること

- READMEによると、竖屏短剧・带货视频向けに、制作フロー、AI動画の分段生成と质检、参考動画の分析、小说から短剧への前期制作、商品紹介脚本、原创配乐などの技能を収録。video-generationは抽帧・参考対比・音声质检・失敗段修復、music-productionは作谱・采样音色渲染・混音母带とWAV/FLAC/MP3・MIDI・分轨出力を用途として説明している。これらはREADME記載の機能で、独立した品質実測は確認できていない。

## 目的・背景

- READMEは、Muse向けに竖屏短剧と带货视频の制作技能をまとめたものと説明し、「免费技能」「不绑卡、不充值、不接付费 API」と掲げている。ライセンスと実行条件は技能ごとに異なる。

## 依存関係

- README記載では、video-creationはFFmpeg、MoviePy、Kokoro TTS（kokoro-onnx）、faster-whisper、Pillowを使用し、Kokoroの推移依存にGPLコンポーネント（espeak-ng）が含まれる。music-productionはFluidSynthとFFmpegが必要。video-generationの质检スクリプトはローカルPythonとFFmpegを使用。rea-videoはPython 3.10+、opencv-python-headless、PyYAML、lumreelsはNode >=22、toonflow-appはBunが必要。shuohaoの7技能、product-story、muse-video-replicaはコピーのみで依存なしとREADMEに記載。

## 実行条件

- README記載の導入方法は、`skills/`内の利用する技能ディレクトリをMuseのカスタム技能ディレクトリ（例：`~/workspace/custom-skills/`）へコピーすること。技能ごとに追加ツールや実行条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、`skills/`から使いたい技能ディレクトリをMuseのカスタム技能ディレクトリ（例：`~/workspace/custom-skills/`）へコピーする。追加依存がある技能はREADME記載の条件を満たしてから利用する。

## 変更履歴

- 2026-12-27: 初回登録

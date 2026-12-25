---
name: "autoRecording"
genre: "video-gen"
url: "https://github.com/OrrrGE/autoRecording"
repo: "OrrrGE/autoRecording"
license: "MIT"
stars: 36
language: "Python"
created: "2026-11-19"
updated: "2026-11-24"
forks: 6
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 4160
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応環境・対応言語・音声エンジンは作者の説明で、独立した動作検証は未実施。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2123734233156075634"]
fetched_at: "2026-12-25T19:36:53.649848+00:00"
---

# autoRecording

## 出来ること

- Webアプリを操作してデモ動画を作成する。READMEによると、PlaywrightでヘッドレスChromiumを操作して画面を録画し、1920×1080・60 fpsでレンダリングする。カメラ移動、強調表示、手順番号、章、字幕に対応。ナレーションは任意で、ローカルのQwen3-TTS（NVIDIA GPU）、Kokoro（CPU）、またはOpenAI互換・ElevenLabs・DashScopeのリモートAPIを選べる。READMEは10言語に対応すると説明している。

## 目的・背景

- Pythonのstoryファイルに表示・発話内容を記述し、Webアプリの録画、動画レンダリング、任意のナレーション追加、出力の検査を行う。Claude Code / Codex向けスキルとしても、単体のPythonパイプラインとしても利用できるとREADMEに記載。

## 依存関係

- READMEの記載では、録画にPlaywrightとヘッドレスChromiumを使用。ナレーションは選択したエンジンに依存し、Qwen3-TTSはNVIDIA GPU、KokoroはCPU、またはリモートAPIを利用する。詳細な依存関係はリポジトリの環境ガイドを参照。

## 実行条件

- README記載の対応OSはLinux、Windows、macOS。録画とレンダリングにはGPU不要。ナレーションはQwen3-TTS利用時にNVIDIA GPU、Kokoro利用時にCPU、またはリモートAPIを使用する。

対応言語: READMEはナレーションについて10言語対応と記載。言語一覧および機能ごとの詳細条件はこのREADME抜粋では不明。（出典: https://github.com/OrrrGE/autoRecording）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、`python3 scripts/demo_env.py setup`を実行。その後、`scripts/demo_record.py --story examples/selftest/story.py --work /tmp/demo-selftest`で録画し、`scripts/demo_render.py --work /tmp/demo-selftest --check`で検査、`scripts/demo_render.py --work /tmp/demo-selftest --out /tmp/demo-selftest/selftest.mp4`で出力する。任意で` scripts/demo_voice.py --work /tmp/demo-selftest`を実行してナレーションを生成する。

## 変更履歴

- 2026-12-25: 初回登録

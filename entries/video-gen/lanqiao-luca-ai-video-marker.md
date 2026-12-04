---
name: "ai-video-marker"
genre: "video-gen"
url: "https://github.com/Lanqiao-Luca/ai-video-marker"
repo: "Lanqiao-Luca/ai-video-marker"
flags: ["unverified"]
risk_notes: "Windows/Linuxでの実行は未実測とREADMEに記載。画像・音声生成、音声、画像から動画への変換、剪映の機能は利用者の助手やローカル環境に依存する。"
stars: 551
forks: 13
open_issues: 0
size_kb: 836521
language: "Python"
created: "2026-10-25"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 49
commits_90d: 69
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ganfanren_ai/status/2120435049825030166"]
fetched_at: "2026-12-02T05:43:27.390127+00:00"
---

# ai-video-marker

## 出来ること

- READMEによると、創意・分鏡・素材からアニメーション、音楽、書き出しまでのAI動画制作ワークフローと、実行可能なPython製ピクセルアニメーション例、AI漫画の制作例を提供する。Pythonツールで動画の生成、検査、コンタクトシート作成、素材一覧・検証・プレビューができる。生画像・音声・画像から動画への生成や剪映の能力は、利用者の助手とローカル環境による。

## 目的・背景

- 動画制作の手順を理解し、実行・拡張できるようにすることが目的。制作知識、実行可能なツール、作品展示を同じリポジトリで提供し、制作の継続や素材の再利用に向けた手順・テンプレートも収録する。

## 依存関係

- README記載の新手向けPython動画生成では、Pillowがプログラム描画を担当し、imageio-ffmpegがFFmpegを提供する。システムにFFmpegが既にあれば利用可能とされる。requirements.txtからのインストール手順も記載されている。

## 実行条件

- README記載の新手向け手順はPython 3.9以上。仮想環境を作り、requirements.txtをインストールした後、tools/doctor.pyとtools/make_video.pyを実行する。API Key、Node.js、非公開素材は不要とREADMEに記載。macOSで実行済み、Windows/Linuxは未実測。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：`python3 -m venv .venv`、`source .venv/bin/activate`、`python -m pip install -r requirements.txt`、`python tools/doctor.py`、`python tools/make_video.py`。Windowsでは`py -3 -m venv .venv`と`.venv\Scripts\activate`を案内している。動作確認済み環境はmacOS。

## 変更履歴

- 2026-12-04: 初回登録

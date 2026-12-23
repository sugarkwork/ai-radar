---
name: "Kawaii Shorts"
genre: "video-gen"
url: "https://github.com/Fukahi/kawaii-shorts"
flags: ["unverified"]
risk_notes: "手順の出典は公式READMEです。この候補の独立した再現確認はしていません。READMEではWindowsは非対応、macOSとWSL2は未確認とされています。"
repo: "Fukahi/kawaii-shorts"
stars: 16
forks: 2
open_issues: 0
size_kb: 23198
language: "Python"
created: "2026-12-10"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135359717836812418"]
fetched_at: "2026-12-23T05:02:54.724720+00:00"
---

# Kawaii Shorts

## 出来ること

- 公式READMEによると、PSDのキャラクターパーツとJSON台本から、音声・字幕・動き・音を含む1080×1920、30fpsの縦型動画を書き出します。台本ではセリフの読み、表情、セリフごとの演出などを指定します。READMEは、呼吸・まばたき・視線の動き、髪などのばね物理、音量に合わせた口の動きも説明しています。BGMと効果音は数式から合成すると記載されています。

## 目的・背景

- キャラクター素材と台本から、ショート動画を作成するためのPythonツールです。READMEにはサンプル素材と5本分の台本・設定が含まれるとあります。作者は4コアCPUで約50秒の動画を書き出す時間を約2分半〜3分と報告しています。これはREADME中の作者による環境・結果の説明で、独立した測定値ではありません。

## 依存関係

- READMEの手順では、描画・動き・音の処理用にPython環境を1つ、音声合成用にPython 3.11の環境を別に作ります。FFmpegが必要です。音声合成にStyle-Bert-VITS2を使い、初回実行時にOpenJTalk辞書とWhisper smallモデルを取得すると説明されています。フォントと声のモデルも手順に従って取得します。コードのライセンスはMITですが、キャラクター素材・デモ画像、声のモデル、フォントには別の条件があります。

## 実行条件

- READMEが開発時に動作を確かめた環境はLinux x86_64、描画等にPython 3.13、音声合成にPython 3.11、FFmpeg 6.1（libx264入り）、4コア・メモリ15GBです。別の確認環境としてUbuntu 24.04、描画等にPython 3.12、FFmpeg 8.1、メモリ7.8GBも記載されています。READMEではWindowsは非対応、macOSとWSL2は未確認です。書き出しは複数プロセスを使い、1プロセスあたり約550MBのメモリを使うとの説明があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 以下は公式READMEに掲載されたサンプルのおしゃべり動画の手順です。UbuntuではFFmpegを入れ、リポジトリを取得して2つのPython環境を作成します。

```bash
sudo apt install ffmpeg
git clone https://github.com/Fukahi/kawaii-shorts
cd kawaii-shorts
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
python3.11 -m venv .venv-voice
.venv-voice/bin/pip install torch==2.15.0 --index-url https://download.pytorch.org/whl/cpu
.venv-voice/bin/pip install -r requirements-voice.txt
.venv/bin/python scripts/get_fonts.py
.venv-voice/bin/python scripts/get_voice_model.py
scripts/make_talk.sh examples/talk_hayai/script.json work/hayai out/hayai.mp4
```

READMEでは、`python3.11`がない場合はuvでPython 3.11を用意する代替手順も案内しています。初回実行時には辞書やWhisperモデルが自動取得されるとの説明があります。

## 変更履歴

- 2026-12-23: 初回登録

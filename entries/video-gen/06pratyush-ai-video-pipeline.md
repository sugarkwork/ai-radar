---
name: "AI Video Studio"
genre: "video-gen"
url: "https://github.com/06pratyush/ai-video-pipeline"
repo: "06pratyush/ai-video-pipeline"
license: "MIT"
stars: 20
language: "Python"
created: "2026-04-28"
updated: "2026-12-25"
forks: 13
open_issues: 6
commits_30d: 44
commit_cadence: "daily"
commits_90d: 60
size_kb: 2663
archived: false
flags: ["unverified"]
risk_notes: "README記載のRTX 4060 Laptopでの動作・所要時間は作者の報告で、独立検証ではありません。READMEは途中までの添付範囲で確認したため、未表示の後続情報は評価していません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/06pratyushp/status/2130714185407574378"]
fetched_at: "2026-12-28T09:34:27.559971+00:00"
---

# AI Video Studio

## 出来ること

- READMEによると、テキスト台本をシーンごとのプロンプトに展開し、FLUXでキャラクター参照画像とキーフレームを作成、Wan2.2をComfyUI経由で動かして動画化します。RIFEで24 fpsから48 fpsへ補間し、Kokoro TTSのナレーション、faster-whisperによる単語単位の字幕タイミング、ACE-Stepの音楽をFFmpegでまとめてMP4を作成する構成です。Windows、Linux、macOS対応と記載されています。

## 目的・背景

- 作者は、ローカルGPU上で処理し、クラウド描画やAPIキーを使わずに台本から動画を作るオープンソースの代替手段として説明しています。対応用途として解説動画、短尺動画、ナレーション付きドキュメンタリー、製品デモ、チュートリアル、ニュース要約を挙げています。

## 依存関係

- README記載の構成要素はGemma（Ollama経由）、FLUX、Wan2.2、ComfyUI、RIFE、Kokoro TTS、faster-whisper、ACE-Step、FFmpegです。モデルの種類・サイズ・ライセンスはREADMEのv2モデル表に記載されています。

## 実行条件

- READMEはWindows 10/11、Ubuntu 22.04以降、macOS 12以降、NVIDIA GPU 8 GB VRAMを要件として掲げています。Python 3.10以降、Electron 31、React 18、FastAPI 0.111、CUDA 12.1の表示もあります。作者はRTX 4060 Laptop（8 GB VRAM、16 GB RAM）で構築・検証したと記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsの例として、`venv311\\Scripts\\python.exe scripts\\setup_models.py`でモデルを取得し、`venv311\\Scripts\\python.exe scripts\\doctor.py`で各段階の準備状況とGPU利用を確認してから、`venv311\\Scripts\\python.exe scripts\\render_story.py stories\\noahs_ark.json`を実行します。処理段階はvoice、refs、keyframes、clips、smooth、music、editで、既存ファイルをスキップして再開できるとREADMEにあります。特定シーンの再生成例は`--stage keyframes --only 8`の後に`--stage clips --only 8`です。

## 変更履歴

- 2026-12-28: 初回登録

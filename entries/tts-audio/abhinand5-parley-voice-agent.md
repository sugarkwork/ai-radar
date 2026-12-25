---
name: "Parley Voice Agent"
genre: "tts-audio"
url: "https://github.com/abhinand5/parley-voice-agent"
repo: "abhinand5/parley-voice-agent"
stars: 10
forks: 0
open_issues: 0
size_kb: 5313
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2133460695429636310"]
fetched_at: "2026-12-25T06:19:08.750212+00:00"
---

# Parley Voice Agent

## 出来ること

- READMEによると、Fish Audio Realtime1-MiniとS2-Proを使うローカルの全二重音声エージェント。会話中の割り込み、テキストチャット、ペルソナ別のSQLite記憶、音声クローン、GPU情報取得、Python実行、SVG描画を提供する。任意でMCP検索を設定できる。Thinker、ATD、TTSの量子化モデルを公開し、32 GB GPUでの同時動作を著者が報告している。性能値は著者の測定であり、独立検証は未実施。

## 目的・背景

- React UIとNode.jsブリッジを、duplex/の推論スタックに接続する構成。ThinkerはExLlamaV3、発話区切り検出はATD、音声合成はaudio.cppを使用する。UI・ブリッジ・起動サーバースクリプトはMIT。ThinkerとATDはFish Audio Community License 1.1、S2-ProはFish Audio Research Licenseに従う。

## 依存関係

- Node.js 24以上、Docker、Python 3、モデル取得用のhf CLI、VulkanまたはCUDA対応でビルドしたaudio.cpp。PythonのPillowはPNG生成時に任意。MCP検索を使う場合はdata/mcp.jsonでSearXNGとFirecrawlを設定する。

## 実行条件

- Linuxと32 GB GPU。READMEではAMD Radeon AI PRO R9700（ROCm＋Vulkan）とNVIDIA RTX 5090（CUDA 12.8＋NVIDIA Container Toolkit）を試験対象としている。著者報告では全モデルと64Kコンテキストで約30.2～31.0 GiBのVRAMを使用する。audio.cppは8081番ポートで動作する必要がある。音声入力には有線ヘッドホンを推奨。Bluetoothヘッドホンを使う場合は別の有線またはUSBマイクを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/abhinand5/parley-voice-agent.git`、`cd parley-voice-agent`、`npm install`、`npm run build`を実行する。
2. `./duplex/download_models.sh`で約27.2 GiBのチェックポイントを取得する。
3. audio.cppをGPUに合わせてビルドし、`duplex/s2pro/agent.wav`をvoices/へコピーする。`duplex/s2pro/server.example.json`を基にserver.jsonを作り、backendをAMDではvulkan、NVIDIAではcudaに設定し、pathにS2-ProのGGUFを指定する。
4. AMDでは `docker build -f duplex/Dockerfile.r9700 -t fish-duplex-r9700:latest duplex` の後、`AUDIOCPP_DIR=~/audio.cpp ./duplex/launch_r9700.sh`。NVIDIAでは `docker build -f duplex/Dockerfile.cuda -t fish-duplex-cuda:latest duplex` の後、`AUDIOCPP_DIR=~/audio.cpp ./duplex/launch_nvidia.sh`。
5. `npm start`でUIを起動し、音声オーバーレイでFull-Duplexを選択する。

## 変更履歴

- 2026-12-25: 初回登録
